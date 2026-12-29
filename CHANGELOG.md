# Changelog

All notable changes to this project are listed here. The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and the project uses [Semantic Versioning](https://semver.org/).

## [0.3.0] - 2026-12-29

### Added

- Review depth: Quick, Standard or Deep, chosen from the risk of the change, or set with `--quick` and `--deep`.
- Frontend lens: reuse, state, request lifecycle, leaving the page, forms, accessibility, languages.
- Implementation plan in reviews before implementation: files, order, migration, environment variables, tests, blockers.
- Finding origin in `--diff` mode: `Introduced`, `Pre-existing` or `Integration conflict`.
- Evidence labels that say what was really done: `Inferred`, `Read`, `Test run`, `Measured`, `Reproduced`, `Fix confirmed`.
- `evals/scenarios.md`: six behaviour checks to run by hand before a release.

### Changed

- The report is shorter by default. The change map, alternatives and smaller findings appear in Deep reviews and saved reports.
- Findings are sorted by severity and harm. The number score is used only in `--batch`.
- Lenses run one after another; subagents are only for Deep reviews of a large area.
- `--save` writes outside the repository unless the project profile names a folder.
- "None found" from stack detection now means "search the code", so custom workers are not missed.

### Fixed

- `--diff` compared with the default branch even when the pull request targets another one.
- `--diff` missed staged, unstaged and untracked work.
- Inline review threads were not read, because `gh pr view --comments` leaves them out.

## [0.2.1] - 2026-11-13

### Added

- The report opens with "What the ticket asks": two or three plain lines on what the ticket asks for in business terms, so a misreading is caught before the findings. An unclear goal is said there instead of guessed.

## [0.2.0] - 2026-11-12

### Added

- In-flight work: the skill finds open, unmerged pull requests for the item and its linked items (parent, sub-tasks, blockers, related) with `gh`, `glab`, tracker development links or branch names, and reads their diffs.
- Each finding has a status: `Open`, `In PR #n` or `Conflicts with PR #n`. The report has an "In-flight work" section.

## [0.1.1] - 2026-11-12

### Changed

- README: a short use case for each lens and each option.
- Intake: list searches ask only for the fields they need, to keep large Jira results small.

## [0.1.0] - 2026-11-12

### Added

- `design-preflight` skill for Claude Code and OpenAI Codex.
- Intake from Jira, GitHub, GitLab, Linear, files and pasted text.
- Five review lenses: database, latency, architecture, security, reliability.
- Constraint-challenging proposals written as decision records with a within-rules alternative.
- `--diff`, `--batch`, `--lens`, `--strict`, `--open`, `--measure` and `--save` modes.
- `detect_stack.sh` for stack detection.
- `install.sh` for user-wide or per-project installs, with uninstall.
- Claude Code plugin marketplace manifest.
