# Diff mode: what to compare, and who caused what

Use this for `--diff`, and when the input is a pull request.

## 1. Choose the base

Take the first one that exists, and write the base and why you chose it in the report header:

1. The base the user named (`--diff staging`).
2. The base of the branch's open pull request: `gh pr view --json number,baseRefName` or `glab mr view`. In a stack of pull requests this is another feature branch, and that is correct.
3. `Base branch` in the project profile.
4. A written rule in `AGENTS.md`, `CLAUDE.md` or `CONTRIBUTING.md` ("branch from `staging`").
5. The repository's default branch, as a last resort. Say that it is a guess.

Compare with the remote copy (`origin/<base>`) when there is one, because the local copy may be old.

**Sanity check.** Count the changed files before you read them. If there are far more than the ticket could explain, the base is probably wrong. Count again against the other long-lived branches (`main`, `staging`, `develop`). Use the one that fits and say so, or ask. Do not review hundreds of unrelated files.

## 2. Collect all of the work

`git diff <base>...HEAD` sees only commits. Work is often reviewed before it is committed, so cover all four states:

```bash
start=$(git merge-base HEAD origin/<base>)
git status --short                              # what is staged, unstaged and untracked
git diff --stat "$start"                        # committed + staged + unstaged, tracked files
git diff "$start" -- . ':(exclude,glob)**/.env*'
git ls-files --others --exclude-standard        # untracked files: read these one by one
```

- Never open `.env` files or other files that hold secrets, tracked or not. List them by name only. An untracked one that is not ignored is a finding.
- If a file has both staged and unstaged changes, review the working copy and mention that the commit would differ from it (`git diff --cached <file>`).
- Say in the header what was covered, for example "11 files: 8 committed, 2 unstaged, 1 untracked".
- Do not stage, stash, commit, check out or clean anything.

For a pull request that is not the current checkout, use `gh pr diff <n>` and the base the pull request names. Local uncommitted work is not part of it.

## 3. Read the review threads

Read the review threads of the pull request under review (see "Review threads" in `intake-adapters.md`). Do not repeat a point that a reviewer already made. Say whether each unresolved thread is handled in the code now.

## 4. Say where each problem comes from

Give each finding an **origin**, so the author is not blamed for old problems:

| Origin | Meaning | How to tell |
|---|---|---|
| `Introduced` | This change causes it | The faulty lines are in the diff, or the code worked before the diff changed something it relies on |
| `Pre-existing` | It is already on the base | The same fault is there in `git show <base>:<path>` |
| `Integration conflict` | Each side is fine alone; together they break | The base, or another open pull request, changed something this change relies on: `git log "$start"..origin/<base> -- <path>` |

- Check the base before you write `Introduced`. A line outside the diff is not proof that the problem is old: the diff may have made it reachable.
- If you cannot tell, write `Origin unknown` and name the check that would settle it.
- A `Pre-existing` finding does not block this change unless the change makes it worse or depends on it. Suggest a separate ticket.
- A failing test follows the same rule. Before you blame the change, see whether it fails on the base too, from CI history or in a temporary worktree if the user agrees.

## 5. Spec coverage

Each acceptance criterion → where it is implemented → where it is tested → status: `Done`, `Partial`, `Missing` or `Untested`. Flag changes that are not in the spec (scope creep) and changes that break the project's rules.
