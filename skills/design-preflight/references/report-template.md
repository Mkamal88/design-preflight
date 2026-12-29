# Report template

Pick the layout for the review depth. Leave out sections that are empty, except "Not checked". Say each thing once: the table is the index, and the text below it adds only what the table cannot hold.

## Quick

````markdown
# Design preflight: <ID> — <title>

Source: <link> · Depth: Quick (<reason>) · Date: <YYYY-MM-DD>
Base: <...> · Covered: <...>   (diff mode only)

**What the ticket asks:** <one or two plain sentences>
**Verdict: <Ready | Ready with changes | Needs rework>.** <One sentence.>

- **Change:** `path:line` ...
- **Watch out for:** <a finding with its evidence, or "nothing found">
- **Test:** ...
- **Not checked:** ...
````

## Standard (the default)

````markdown
# Design preflight: <ID> — <title>

Source: <link> · Mode: <pre | diff> · Depth: <Standard | Deep> (<reason>) · Date: <YYYY-MM-DD> · Scale assumed: <...>
Base: <origin/staging (from PR #n)> · Covered: <11 files: 8 committed, 2 unstaged, 1 untracked>   (diff mode only)

## What the ticket asks

<Two sentences in business terms: who needs what, and why.>
Who uses it: <...> · Out of scope: <... only if the ticket says>

## Verdict: <Ready | Ready with changes | Needs rework>

<Two or three sentences: the main reason, and the single most important change.>

## Findings

| # | Severity | Finding | Where | Evidence | Effort | Status |
|---|---|---|---|---|---|---|
| 1 | Blocker | ... | `path:line` | Read, High | S | Open |

(Up to 5 rows. In diff mode add an **Origin** column: Introduced / Pre-existing / Integration conflict.)

**1. <finding title>**
- **Problem:** ... (and why it matters at the stated scale)
- **Fix:** ... (specific: the index columns, the query, the function)
- **Verify by:** the test or measurement that proves the fix

(Details for Blocker and Should findings only. A Consider finding needs one line.)

## Implementation plan (before implementation only)

1. <step, in order> — `files`
2. ...

- **Migration:** <what, and the rollback, or "none">
- **Environment variables:** <names and purpose, or "none">
- **Tests to write:** <one per acceptance criterion, with the file>
- **Depends on / blocked by:** <tickets, open pull requests, decisions, or "nothing">

## Spec coverage (diff mode only)

| Criterion | Implemented in | Tested in | Status |
|---|---|---|---|

## In-flight work

| PR | Item | Branch → base | Overlaps this spec | Note |
|---|---|---|---|---|
| #57 | ABC-120 (parent) | `abc-120-audit-model` → `main` | `prisma/schema.prisma` | Adds the same index as finding 3 |

<Or one line: "No open pull requests found for ABC-123 or its N linked items (searched with gh).">

## Changes to propose for the spec

- Acceptance criterion 3 cannot be tested as written → "<new wording>"
- Missing: <edge case, permission, migration, failure handling>
- Split: <part> into its own ticket, because ...

## Constraint-challenging proposals

<Decision records from constraint-challenging.md. Leave the section out when there are none.>

## Not checked

<Lenses skipped and why; what needs measuring or a staging check, and how; access you did not have.>
````

## Extra sections for Deep and `--save`

Add these at the end:

````markdown
## Change map

| Area | Files | Notes |
|---|---|---|
| Entry points | ... | |
| Data | ... | |
| Services | ... | |
| Closest existing pattern | ... | |
| Tests today | ... | |

## Alternatives considered

<One line each: the option, and why it was not chosen.>

## Other findings

<One line each: severity, finding, evidence, fix.>
````

In a Standard report, end with one line instead when you left something out: "4 smaller findings and the change map are available: ask for the full report."

## Rules

- "What the ticket asks" is at most three lines, in plain business language: no code, tables or endpoints, and no copy of the description or the acceptance criteria. It is your own understanding, so the reader can catch a misreading before the findings. If the goal is unclear or can be read two ways, write that here instead of guessing, and add it to "Changes to propose for the spec".
- Sort by severity, then by harm. Use the evidence labels from Step 7 of `SKILL.md`, and no number scores.
- The plan contains real paths from the Change Map. If a Blocker has to be decided first, make that step 1.
- A finding already fixed in an open pull request stays in the report with status `In PR #n`, so the reviewer of that pull request can check it.
- A conflict between two open pull requests is a finding of its own.
- One finding is one problem. Merge duplicates that came from different lenses.
- Fixes are specific: name the columns, the query, the function, the file.
- Keep it short. A reviewer should read the verdict and findings in under three minutes.

## Batch mode

One table. Items with a Blocker first, then by score (see `--batch` in `SKILL.md`):

| Item | Verdict | Top risk | Effort | Score | Full review? |
|---|---|---|---|---|---|
