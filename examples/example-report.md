# Design preflight: ACME-142 — Export invoices to CSV

> An example report for a made-up project, to show the output format. The paths, numbers and findings are illustrative.

Source: Jira ACME-142 · Mode: pre · Depth: Standard (new feature) · Date: 2026-11-12 · Scale assumed: 120 tenants, largest tenant 400k invoices

## What the ticket asks

Finance managers need to download all invoices for a date range as a CSV file, so they can reconcile them in their accounting tool without asking support for an export.
Who uses it: finance managers in each tenant · Out of scope: PDF export

## Verdict: Ready with changes

The export can be built on the existing job worker, but as written it loads every invoice into memory inside the request and filters by a column with no index. Moving it to a background job with a streamed, keyset-paginated query is the one change that matters most.

## Findings

| # | Severity | Finding | Where | Evidence | Effort | Status |
|---|---|---|---|---|---|---|
| 1 | Blocker | Export runs inside the HTTP request and loads all rows | `src/invoices/router.ts:88` | Read, High | M | Open |
| 2 | Should | No index for `(tenant_id, issued_at)` | `prisma/schema.prisma:212` | Measured, High | S | Conflicts with PR #57 |
| 3 | Should | N+1 on customer names | `src/invoices/service.ts:140` | Read, High | S | Open |

**1. Export runs inside the HTTP request**
- **Problem:** the "download button" maps naturally to a `GET` that builds the file in memory. For the largest tenant that is 400k rows, about 180 MB, and over a minute of work. The load balancer times out at 60 s, and two exports at once would exhaust a 512 MB container.
- **Fix:** add an `invoice_export` job to the existing `jobs` table worker (`src/jobs/worker.ts`); stream rows to object storage in batches of 1,000; notify the user with a signed download link.
- **Verify by:** an integration test with 50k seeded invoices; memory stays under 100 MB.

**2. Missing composite index**
- **Problem:** `WHERE tenant_id = $1 AND issued_at BETWEEN $2 AND $3` uses a sequential scan: 2.1 s on 3M rows locally. PR #57 adds an index on `tenant_id` alone, which this one would make redundant.
- **Fix:** `@@index([tenantId, issuedAt])` in place of the index in PR #57, created with `CREATE INDEX CONCURRENTLY` in a hand-edited migration. After: 14 ms.
- **Verify by:** EXPLAIN shows an Index Scan.

**3. N+1 on customer names**
- **Problem:** `customer` is loaded per invoice inside the loop: one query per row.
- **Fix:** `include: { customer: { select: { name: true } } }` in the batch query.
- **Verify by:** the query count in the export test goes from N+1 to N/1000.

## Implementation plan

1. Agree one index with the author of PR #57 — `prisma/schema.prisma`
2. Add the streamed, keyset-paginated query — `src/invoices/service.ts`
3. Add the `invoice_export` job — `src/jobs/worker.ts`
4. Add the endpoint that starts the job, with the role and tenant check — `src/invoices/router.ts`
5. Add the button, with its "preparing" and "failed" states — `src/web/InvoiceList.tsx`

- **Migration:** one index, created concurrently. Rollback: drop the index.
- **Environment variables:** none; the storage bucket is already configured.
- **Tests to write:** large export, wrong tenant refused, retry after a failed job (`src/invoices/export.test.ts`)
- **Depends on / blocked by:** PR #57, and a decision on who may export.

## In-flight work

| PR | Item | Branch → base | Overlaps this spec | Note |
|---|---|---|---|---|
| #57 | ACME-140 (parent) | `acme-140-filters` → `main` | `prisma/schema.prisma` | Adds an index on `tenant_id` only; see finding 2 |

## Changes to propose for the spec

- Acceptance criterion 2 "export is fast" cannot be tested → "An export of 100k invoices completes within 2 minutes and the user is notified."
- Missing: who may export (admins only?), and whether exports include cancelled invoices.

## Constraint-challenging proposals

### P-1: Managed queue for exports (SQS)

- **Rule affected:** AGENTS.md, "Background work uses database tables"
- **Problem:** none at the stated scale. The `jobs` table handles about 5 jobs per second today.
- **Recommendation:** do not adopt. Revisit when job volume passes 50 per second or exports need separate scaling.

## Not checked

- Frontend download flow (no UI design attached to the ticket).
- Object storage costs.
