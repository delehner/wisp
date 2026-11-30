# git-integration Specification

## Purpose

Git and GitHub operations of the pipeline: clone, empty repositories, branch names, local excludes, push, rebase, PR creation with `gh` and evidence comments (`src/git/mod.rs`, `src/git/pr.rs`).

## Requirements

### Requirement: Clone or update

`clone_or_prepare` SHALL clone the repository into `<work_dir>/<repository-name>` when there is no `.git` there, and otherwise run `git fetch --all`; when `git fsck --full` fails on an existing clone it SHALL delete the clone and clone again. A missing `origin/<base>` on an existing clone SHALL only produce a warning.

#### Scenario: Corrupted clone

- **WHEN** the existing clone fails `git fsck`
- **THEN** the clone directory is removed and the repository is cloned again

### Requirement: Empty repository seeding

When a fresh clone has no commits, the pipeline SHALL create the base branch, commit `chore: initial commit` (empty) and push it to `origin`, and report the repository as empty so that the pipeline works on the base branch.

#### Scenario: New repository

- **WHEN** the target repository on GitHub has no commits
- **THEN** `wisp` pushes an empty `chore: initial commit` to the base branch before running agents

### Requirement: Branch names

The default working branch name SHALL be `agent/<slug>-<YYYYMMDD>`, where the slug is the PRD title lowercased with every run of non-alphanumeric characters replaced by a single `-`, and the date is computed approximately from the system clock without a date library.

#### Scenario: Title with punctuation

- **WHEN** the PRD title is `Add Login: OAuth & SSO`
- **THEN** the branch starts with `agent/add-login-oauth-sso-`

### Requirement: Pipeline artifacts stay out of git status

The pipeline SHALL append `.agent-progress/`, `.pipeline/`, `logs/` and `.devenv/.devcontainer/` to `.git/info/exclude` of the clone (each only once), and MUST NOT change the repository's `.gitignore`.

#### Scenario: Running twice

- **WHEN** two pipelines run on the same clone
- **THEN** each pattern appears once in `.git/info/exclude`

### Requirement: Push with rebase retry

Pushing the working branch SHALL run `git push -u origin HEAD`; when the push is rejected because the remote branch moved, it SHALL rebase onto `origin/<branch>` and retry, aborting the rebase and failing on conflict.

#### Scenario: Remote branch moved

- **WHEN** the push of the working branch is rejected as non-fast-forward
- **THEN** `wisp` rebases onto `origin/<branch>` and pushes again

### Requirement: Pull request creation

`create_pull_request` MUST refuse to open a PR when the current branch is not the pipeline's working branch. It SHALL push the branch and open the PR with the `gh` CLI (`pr create --base <base> --head <branch> --title "[agent] <prd-slug>"`), with the body taken from `docs/architecture/<prd-slug>/pr-description.md` when that file exists and otherwise `Automated PR for <prd-slug>`, and SHALL return the PR URL printed by `gh`.

#### Scenario: PR with the architect's description

- **WHEN** the agents wrote `docs/architecture/login/pr-description.md`
- **THEN** the PR titled `[agent] login` uses that file as its body

### Requirement: Evidence comments

After the PR is created, for each agent in the evidence list that has a known report (`tester` → `test-report.md`, `performance` → `performance-report.md`, `secops` → `security-report.md`, `dependency` → `dependency-report.md`, `infrastructure` → `infrastructure.md`, `devops` → `devops.md`) in `docs/architecture/<prd-slug>/`, the pipeline SHALL post a PR comment `## <agent> Report` followed by the report; missing or empty reports SHALL be skipped, and a failed comment SHALL only log a warning.

#### Scenario: Tester report

- **WHEN** `docs/architecture/login/test-report.md` exists and `tester` is in `EVIDENCE_AGENTS`
- **THEN** the PR gets a comment starting with `## tester Report`

### Requirement: Resilient stash

Before switching branches or rebasing, a dirty working tree SHALL be stashed, retrying up to 3 times and repairing a stale `index.lock`, a corrupted index or unmerged entries between attempts; the stash SHALL be popped afterwards.

#### Scenario: Stale index lock

- **WHEN** `git stash` fails because `.git/index.lock` was left behind
- **THEN** `wisp` removes the stale lock and retries the stash

## Uncertainties

- Branch names: the date uses 365-day years and 30-day months (`chrono_lite_today`), so it can differ from the calendar date.
- Pull request creation: the PR is opened ready for review, not as a draft; Denilson's personal rule of draft PRs targets his agent sessions, and it is not decided whether it should apply to PRs opened by `wisp` on target repositories.
