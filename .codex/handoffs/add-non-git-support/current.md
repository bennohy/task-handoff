# Task Handoff

Task: add-non-git-support
Goal: Add a minimal, safe Non-Git project-root fallback while preserving existing Git repository behavior.

## Current State
The skill and README now support Git-first operation with a guarded Non-Git fallback, including later Non-Git-to-Git transitions and unborn repositories. README identifies v0.1 as the latest release and v0.2 as the unreleased development version. The USER-scope installation is synchronized. Codex did not create a release, tag, commit, Git repository, or USER-skill content beyond the authorized synchronization; repository HEAD advanced externally during the task.

## Completed Work
- Read `SKILL.md`, `agents/openai.yaml`, `README.md`, and applicable global instructions.
- Added explicit Git/Non-Git root selection, mode-specific validation, additive metadata, legacy-handoff compatibility, and resume/recover behavior.
- Strengthened case-sensitive task-ID and separator-aware path containment guidance, including Relevant Files and broad-workspace ambiguity.
- Updated `README.md` with mode differences, schema compatibility, validation evidence, and remaining Desktop/filesystem limits.
- Completed independent isolated Non-Git Create, Checkpoint, Handoff, and read-only Resume forward testing.
- Defined same-root Non-Git-to-Git reconciliation, partial validation for repositories with no commits, and safe recovery when the Git root changes.
- Clarified README version status as released v0.1 and development v0.2 (Unreleased).
- Synchronized the repository `SKILL.md` to the current USER scope installation.

## Decisions
- Preserve Git as the preferred mode and keep all existing Git validation and stale-state checks.
- Keep the schema backward compatible by retaining `Repository State`, `Branch`, and `Last Known Commit` while adding `Mode`, `Project Root Source`, and `Git Validation`.
- Do not add scripts or references; the focused instructions remain small enough to keep in `SKILL.md`.
- Leave `agents/openai.yaml` unchanged because its UI metadata and invocation policy remain accurate.
- Require a second read-only Git check before classifying a failed HEAD as an unborn repository.
- Never read or migrate an old handoff outside the canonical path after a root change.

## Changed Files
- `SKILL.md`
- `README.md`
- `.codex/active-task`
- `.codex/handoffs/add-non-git-support/current.md`
- USER scope installed `task-handoff/SKILL.md` (outside the repository)

## Validation
- Git mode root, branch, HEAD, and status checks passed with the existing repository.
- Static frontmatter, Git-command, root-ambiguity, schema, Task ID, and containment checks passed.
- Invalid slash, backslash, dot, traversal, drive, absolute, uppercase, and repeated-hyphen Task IDs were rejected.
- Normalized traversal and sibling-prefix containment traps were rejected.
- Independent Non-Git Create, Checkpoint, Handoff, and Resume forward test passed with zero false Git-validation claims.
- Transition decision-table tests passed for existing Git, confirmed unborn Git, ambiguous HEAD failure, explicit Non-Git, and ambiguous Non-Git roots.
- Existing Git regression checks passed; `git rev-list --count --all` returned `2`.
- An actual unborn repository was not created because `git init` remains outside the authorized scope.
- README version labels, UTF-8/LF format, and final newline were verified.
- Installed and repository `SKILL.md` SHA-256 hashes match; frontmatter, Non-Git, transition, and unborn rules were verified.
- The installed package did not receive repo-local `.codex` state.
- After synchronization, Git HEAD was externally advanced to `ade66992e0c2ded75c6fc8b15f117d9c93f55689`; root, `main`, HEAD, and status were revalidated.
- `git diff --check` passed; files remain UTF-8 without BOM, LF-only, with final newlines.
- The bundled `quick_validate.py` could not run because its environment lacks the `yaml` module; an equivalent scoped static check passed without installing dependencies.

## Failed Attempts
- The normal sandbox helper intermittently returned `helper_unknown_error`; escalated read-only commands and the direct Codex apply-patch entrypoint were used.
- `quick_validate.py` exited before validation with `ModuleNotFoundError: No module named 'yaml'`.

## Blockers
- None

## Remaining Work
1. None

## Relevant Files
- `SKILL.md`
- `README.md`
- `agents/openai.yaml`

## Repository State
Mode: Git
Project Root Source: Git top-level
Git Validation: Verified
Branch: main
Last Known Commit: ade66992e0c2ded75c6fc8b15f117d9c93f55689

Updated: 2026-09-18T16:51:14+08:00
