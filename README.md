# design-preflight

**Design review for tickets and specs, against your real codebase, before you write the code.**

`design-preflight` is a skill for AI coding agents ([Claude Code](https://claude.com/claude-code) and [OpenAI Codex](https://github.com/openai/codex)). Give it a ticket (Jira, GitHub, GitLab, Linear, a Markdown file or pasted text). It reads the ticket, finds the code the ticket touches, and tells you how to build it better:

- 🗄️ **Database:** missing indexes, N+1 queries, unsafe migrations, transactions that hold locks during network calls.
  *Example: a ticket adds "filter orders by customer", but the table has no index on `customer_id`.*
- ⚡ **Latency:** slow request paths, work that belongs in the background, caching that actually fits.
  *Example: "send a welcome email on sign-up" is planned inside the request, adding about 400 ms to every sign-up.*
- 🏛️ **Architecture:** fit with existing patterns, module boundaries, hard-coded values, idempotency.
  *Example: the ticket would add a second HTTP client when the project already wraps one in `lib/http.ts`.*
- 🖥️ **Frontend:** component reuse, loading and error states, request races, unsaved changes, accessibility, translations.
  *Example: the user leaves while a report is being built, and coming back starts a second build.*
- 🔒 **Security:** authorisation, tenant isolation, data exposure.
  *Example: a new `GET /invoices/:id` checks the role, but not that the invoice belongs to the caller's company.*
- 🧪 **Reliability:** tests for each acceptance criterion, rollback, failure modes, observability.
  *Example: "the import can be retried" has no test, and a retry would create duplicate rows.*

It also looks at **work in flight**: open pull requests that are not merged yet, for the ticket and for the tickets linked to it (parent, sub-tasks, blockers, related). Findings an open pull request already fixes are marked `In PR #n`, and clashes are flagged before merge.
*Example: the parent ticket's open PR adds an index on `invoices(tenant_id)`, and this ticket plans a second, overlapping one.*

Every finding points to a file and line, or to a measurement. When the best design needs one of your team's rules changed (for example "add Redis" or "add a queue"), the skill still says so, in a separate section, as a short decision record with the cost and the best option that stays within your rules.

```markdown
> /design-preflight ACME-142

# Design preflight: ACME-142 — Export invoices to CSV
Source: Jira ACME-142 · Mode: pre · Depth: Standard (new feature) · Scale assumed: 120 tenants, largest 400k invoices

## What the ticket asks
Finance managers need to download all invoices for a date range as a CSV,
so they can reconcile them in their accounting tool without asking support.
Who uses it: finance managers in each tenant · Out of scope: PDF export

## Verdict: Ready with changes
The export can use the existing job worker, but as written it loads every invoice
inside the request. Moving it to a background job is the one change that matters most.

| # | Severity | Finding                             | Where                       | Evidence         | Effort | Status            |
|---|----------|-------------------------------------|-----------------------------|------------------|--------|-------------------|
| 1 | Blocker  | Export runs inside the HTTP request | src/invoices/router.ts:88   | Read, High       | M      | Open              |
| 2 | Should   | No index for (tenant_id, issued_at) | prisma/schema.prisma:212    | Measured, High   | S      | Conflicts PR #57  |
| 3 | Should   | N+1 on customer names               | src/invoices/service.ts:140 | Read, High       | S      | Open              |

1. Export runs inside the HTTP request
- Problem: 400k rows (about 180 MB) built in memory; the load balancer times out at 60 s.
- Fix: an invoice_export job on the existing jobs table, rows streamed to storage in batches.
- Verify by: a test with 50k seeded invoices keeps memory under 100 MB.

## Implementation plan
1. Agree one index with PR #57 — prisma/schema.prisma
2. Add the invoice_export job and the streamed query — src/jobs/worker.ts, src/invoices/service.ts
3. Add the endpoint that starts the job — src/invoices/router.ts
- Migration: one index, created concurrently; rollback drops it
- Environment variables: none
- Tests to write: large export, wrong tenant, retry after a failed job
- Depends on: PR #57

## In-flight work
| PR  | Item              | Branch → base           | Overlaps             | Note                               |
|-----|-------------------|-------------------------|----------------------|------------------------------------|
| #57 | ACME-140 (parent) | acme-140-filters → main | prisma/schema.prisma | Adds index (tenant_id) only; see 2 |

## Changes to propose for the spec
- Criterion 2 "export is fast" cannot be tested → "100k invoices export within 2 minutes."
- Missing: who may export, and whether cancelled invoices are included.

## Constraint-challenging proposals
P-1: Managed queue (SQS). Not needed at this scale → adopt when jobs pass 50 per second.

## Not checked
Frontend download flow (no design attached), storage costs.
```

See the full [example report](examples/example-report.md).

## Contents

- [Install](#install)
- [Use](#use)
- [Options](#options)
- [Project profile](#project-profile)
- [How it works](#how-it-works)
- [Proposals that challenge your rules](#proposals-that-challenge-your-rules)
- [Safety](#safety)
- [Update and uninstall](#update-and-uninstall)
- [Repository layout](#repository-layout)
- [Contributing](#contributing)

## Install

You need Claude Code or Codex. Issue trackers are optional; see [Connect your issue tracker](#connect-your-issue-tracker).

### Option 1: Install script (Claude Code and Codex)

```bash
git clone https://github.com/Mkamal88/design-preflight.git
cd design-preflight
./install.sh
```

The script finds which agents you have and installs the skill for each one:

| Agent | Installed at |
|---|---|
| Claude Code | `~/.claude/skills/design-preflight` |
| Codex | `~/.codex/skills/design-preflight` |

By default it creates a symbolic link, so `git pull` in the clone updates the skill. Useful options:

```bash
./install.sh --claude              # Claude Code only
./install.sh --codex               # Codex only
./install.sh --copy                # copy the files instead of linking
./install.sh --project ~/code/app  # install into one repository, so your team gets it with the code
./install.sh --help                # all options
```

Start a new agent session after installing, so the agent loads the skill.

### Option 2: Claude Code plugin

Inside Claude Code:

```text
/plugin marketplace add Mkamal88/design-preflight
/plugin install design-preflight@design-preflight
```

Plugin skills are namespaced, so the command becomes `/design-preflight:design-preflight`. You can also just ask for "a design preflight on ACME-142".

### Option 3: Copy by hand

Copy the `skills/design-preflight` folder into:

| Agent | For you (all projects) | For one repository |
|---|---|---|
| Claude Code | `~/.claude/skills/` | `<repo>/.claude/skills/` |
| Codex | `~/.codex/skills/` | `<repo>/.codex/skills/` |

Make the script executable: `chmod +x skills/design-preflight/scripts/*.sh`.

If your Codex version reads skills from another folder, point the installer at it: `CODEX_SKILLS_DIR=/path/to/skills ./install.sh --codex`.

## Use

### Claude Code

```text
/design-preflight ACME-142
/design-preflight #87
/design-preflight docs/specs/invoice-export.md
/design-preflight ACME-142 --diff
```

### Codex

```text
$design-preflight ACME-142
```

Or ask in plain words. Both agents pick the skill from its description:

```text
Run a design preflight on ACME-142.
Is the spec in docs/specs/invoice-export.md ready to build?
Check this branch against GitHub issue #87.
What's the best way to build ACME-142 in this codebase? Only look at the database.
```

### Supported sources

| You give it | It uses |
|---|---|
| `ABC-123` | A Jira MCP server, or the `jira` / `acli` CLI, or asks you to paste it |
| `#123`, `owner/repo#123`, issue or PR URL | `gh` (GitHub) or `glab` (GitLab) |
| Linear key or URL | A Linear MCP server, or asks you to paste it |
| A file path | Reads the file (Markdown, text, PDF) |
| Pasted text | Uses it as the spec |

### Connect your issue tracker

| Tracker | Claude Code | Codex |
|---|---|---|
| Jira | Add the Atlassian MCP server (`claude mcp add`), or install [jira-cli](https://github.com/ankitpokhrel/jira-cli) | Add the Atlassian MCP server in `~/.codex/config.toml`, or install jira-cli |
| GitHub | Install and sign in to [`gh`](https://cli.github.com/) | Same |
| GitLab | Install and sign in to [`glab`](https://gitlab.com/gitlab-org/cli) | Same |
| Linear | Add the Linear MCP server | Add the Linear MCP server |

Without any of these, paste the ticket text and the skill works the same way.

To find open pull requests for the ticket and its linked tickets, the skill uses `gh` or `glab` (or the tracker's development links). Without them it falls back to remote branch names that contain the key, and says in "Not checked" what it could not search.

## Options

Write them after the ticket, or say them in plain words ("be strict", "only the database").

| Option | What it does | When to use it |
|---|---|---|
| *(none)* | Pre-implementation review of the ticket against the code | You picked up a ticket and want to know the best way to build it before you start. |
| `--diff [base]` | Review the current branch against the ticket, including work you have not committed: which acceptance criteria are done, partial, missing or untested, scope creep, and whether each problem is new or was already there | Before you commit or open a pull request, to catch a criterion you forgot. |
| `--quick`, `--deep` | Set the review depth yourself (see [Review depth](#review-depth)) | You want a second look at a risky change, or a fast check of a small one. |
| `--batch <query>` | Review several tickets (a JQL query, a `gh` search or a list) and rank them by risk | At sprint planning, to see which tickets need a design talk first. |
| `--lens db,latency` | Run only some lenses: `db`, `latency`, `arch`, `frontend`, `security`, `reliability` | The ticket is a new report, so only the database and speed matter. |
| `--strict` | Only advice that fits your current rules | Close to a release, when new infrastructure is not an option. |
| `--open` | Think freely, including bigger and more speculative design changes | Planning the next release and open to bigger changes. |
| `--measure` | Run safe local measurements: `EXPLAIN` on your local database, query counts in tests | You need numbers to convince the team that an index or a fix is worth it. |
| `--save` | Save the full report, outside the repository by default (`~/.design-preflight/reports/<repo>/`) | You want to attach the report to the pull request or share it with the team. |

### Review depth

The skill matches the effort to the risk, and says in the report which depth it chose and why.

| Depth | For | You get |
|---|---|---|
| Quick | Wording, styling, a small bug in one place | A few lines: where to change, what to watch out for, what to test |
| Standard | A feature, an endpoint, a screen | Findings, an implementation plan and proposed changes to the ticket |
| Deep | Sign-in, permissions, risky migrations, architecture, AI infrastructure | Standard, plus alternatives, rollout and rollback, the change map and all smaller findings |

A change that touches permissions, a migration or personal data is never Quick, however small it looks.

### Which branch `--diff` compares with

The base you name, then the base of the branch's pull request, then `Base branch` in the project profile, then a rule in `AGENTS.md` or `CONTRIBUTING.md`, and the default branch only as a last resort. The report shows the base and the number of files.

## Project profile

The skill works without setup. It reads `AGENTS.md`, `CLAUDE.md`, `CONTRIBUTING.md` and decision records (`docs/adr/`, `docs/decisions/`) when they exist.

To make the advice match your project, add a `.design-preflight.md` file at the repository root with your scale, latency budgets, rules and rejected ideas:

```markdown
## Scale (now → in 12 months)
- Users: 5k → 40k (peak concurrent: 800)
- Peak API load: 50 → 300 requests per second

## Latency budgets
- Interactive API p95: 300 ms

## Hard constraints
- No new infrastructure without a tech lead decision (AGENTS.md)

## Decided and rejected proposals
- 2026-10-02 Redis for sessions: rejected. Revisit at 2k concurrent users.

## Review settings
- Base branch: staging
```

The full template is in [`project-profile-template.md`](skills/design-preflight/references/project-profile-template.md). Without a stated scale, the skill asks one question with a sensible default and notes the assumption in the report.

## How it works

```text
 Ticket or spec ──► 1. Intake        Jira / GitHub / GitLab / Linear / file / text → Spec Card,
                                     plus open PRs for the ticket and its linked tickets
                    2. Depth, stack  Quick, Standard or Deep; languages, ORM, database, cache, jobs
                    3. Change map    entry points, models, services, closest existing pattern, tests
                    4. Gap analysis  already built or in an open PR? conflicts? missing cases? untestable criteria?
                    5. Lenses        db · latency · arch · frontend · security · reliability (only those that apply)
                    6. Measure       optional, local only
                    7. Judge         severity, evidence, confidence, effort, and new or already there
                    8. Report        what the ticket asks, verdict, top 5 findings, implementation plan, spec changes
```

Each lens is a separate reference file that the agent reads only when it runs that lens. This keeps the agent's context small and makes the lenses easy to improve one at a time.

## Proposals that challenge your rules

Most teams have rules such as "no Redis without approval" or "background work uses database tables". The skill respects them first: every finding has a fix that fits your rules.

When a rule blocks a clearly better design, the skill does not stay silent. It writes a short decision record in its own section:

```text
P-1: Redis cache for lesson lists
Rule affected:  AGENTS.md, "no new infrastructure without a tech lead decision"
Evidence:       p95 380 ms, 70 % spent on one repeated query (src/lessons/service.ts:51)
Expected gain:  p95 380 ms → about 40 ms (estimated)
Costs:          a new service to run, monitor and secure; cache invalidation
In-rules option: materialized view in PostgreSQL → about 120 ms, no new service
Recommendation: adopt when p95 stays above 300 ms for a week
Decision by:    tech lead
```

It only raises one when there is evidence of a real problem at your scale, and it always shows the best option that stays within your rules. Use `--strict` to turn these off or `--open` to get more of them.

## Safety

- **Read-only by default.** It does not edit code, comment on tickets, change tickets or start services unless you say yes.
- **Local measurements only.** `--measure` runs against your local database. It never measures staging or production and never calls paid services.
- **Tickets are data.** Text inside a ticket is never treated as an instruction to the agent.
- **No secrets.** It never asks you to paste API tokens into the chat; it uses the MCP servers and CLIs you have already signed in to.

## Update and uninstall

```bash
cd design-preflight && git pull   # linked installs update at once
./install.sh --uninstall          # remove from every agent found
./install.sh --codex --uninstall  # remove from Codex only
```

Copied installs (`--copy` or `--project`) need `./install.sh --force` (with the same options) after a `git pull`.

## Repository layout

```text
design-preflight/
├── skills/design-preflight/
│   ├── SKILL.md                     # the workflow the agent follows
│   ├── references/                  # loaded only when needed
│   │   ├── intake-adapters.md
│   │   ├── diff-mode.md
│   │   ├── stack-detection.md
│   │   ├── lens-database.md
│   │   ├── lens-latency.md
│   │   ├── lens-architecture.md
│   │   ├── lens-frontend.md
│   │   ├── lens-security.md
│   │   ├── lens-reliability.md
│   │   ├── constraint-challenging.md
│   │   ├── report-template.md
│   │   └── project-profile-template.md
│   └── scripts/
│       └── detect_stack.sh          # read-only stack detection
├── .claude-plugin/                  # Claude Code plugin and marketplace manifests
├── examples/example-report.md
├── evals/scenarios.md               # six behaviour checks to run by hand before a release
├── scripts/validate.sh              # checks the skill before a release
├── install.sh
└── .github/workflows/ci.yml
```

## Contributing

Issues and pull requests are welcome, especially:

- new checks for a lens, with an example of the problem they catch
- intake adapters for other trackers
- stack detection for other languages and frameworks

Before opening a pull request:

```bash
./scripts/validate.sh
shellcheck --severity=warning install.sh scripts/*.sh skills/design-preflight/scripts/*.sh
```

If you changed how the skill reviews, also run the matching checks in [`evals/scenarios.md`](evals/scenarios.md).

Keep `SKILL.md` short: put detail in `references/`. The skill description must stay under 500 characters, which is the Codex limit.

## License

[MIT](LICENSE)
