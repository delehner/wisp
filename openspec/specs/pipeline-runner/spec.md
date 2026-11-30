# pipeline-runner Specification

## Purpose

Running one pipeline for a PRD × repository: prepare the clone and branch, run the agent sequence, commit, rebase and open the PR (`src/pipeline/runner.rs`, `src/pipeline/mod.rs`).

## Requirements

### Requirement: Default agent order

The default agent list SHALL be, in this order: architect, designer, migration, developer, accessibility, tester, performance, secops, dependency, infrastructure, devops, rollback, documentation and reviewer (`DEFAULT_AGENTS`).

#### Scenario: Pipeline without an agent list

- **WHEN** `wisp pipeline` runs without `--agents`
- **THEN** the 14 agents run in that order

### Requirement: Blocking and non-blocking agents

The agents designer, migration, accessibility, performance, dependency, infrastructure, rollback and documentation SHALL be non-blocking: when they fail or exhaust their iterations, the pipeline logs a warning and continues. Any other agent (including names outside the default list) MUST stop the pipeline with an error when it fails, errors or exhausts its iterations without completing (`NON_BLOCKING_AGENTS`, `is_blocking`).

#### Scenario: Tester fails

- **WHEN** the tester ends with `## Status: BLOCKED`
- **THEN** the pipeline stops with "blocking agent tester failed" and opens no PR

#### Scenario: Documentation fails

- **WHEN** the documentation agent exhausts its iterations without completing
- **THEN** the pipeline logs a warning and moves on to the reviewer

### Requirement: Clone and branch preparation

The pipeline SHALL clone or update the repository in `<work_dir>/<repository-name>`, stash local changes before switching branches and restore them afterwards, and create (or reuse, if it exists) the working branch from `origin/<base>` or from the `--stack-on` branch. On an empty repository it SHALL work directly on the base branch.

#### Scenario: Existing working branch

- **WHEN** the working branch already exists in the clone
- **THEN** the pipeline checks it out instead of creating it

### Requirement: Pipeline workspace files

Before the agents run, the pipeline SHALL write the branch name to `.pipeline/feature-branch`, copy the PRD to `.pipeline/prd.md`, assemble the context file when a `context` is given, and delete and recreate `.agent-progress/`.

#### Scenario: Progress from a previous run

- **WHEN** the clone already has `.agent-progress/developer.md` with `## Status: COMPLETED` from an earlier run
- **THEN** the pipeline deletes `.agent-progress/` before the first agent and the developer runs again

### Requirement: Done PRD

The pipeline SHALL finish successfully without cloning or running agents when the PRD has status Done.

#### Scenario: Done PRD in pipeline

- **WHEN** `wisp pipeline --prd p.md ...` gets a PRD with `> **Status**: Done`
- **THEN** the command logs "PRD already done, skipping" and exits successfully

### Requirement: Stacked base must exist on the remote

With `stack_on` set and without `--skip-pr`, the pipeline MUST fail before running agents when `origin/<stack_on>` does not exist on the remote, with a message asking to push the parent branch or merge its PR.

#### Scenario: Parent branch not pushed

- **WHEN** `wisp pipeline --stack-on agent/base-20261130 ...` runs and that branch is not on `origin`
- **THEN** the pipeline fails citing `git ls-remote --heads origin agent/base-20261130`

### Requirement: Commit, rebase and PR at the end

After the agents, the pipeline SHALL `git add -A` and commit `chore: apply pipeline changes for <slug>` (allowing an empty commit). With `--skip-pr` it SHALL stop there; on a repository that was empty it SHALL push the base branch instead of opening a PR. Otherwise it SHALL rebase the working branch onto the fetched `origin/<base>` (on conflict: abort, warn, continue without rebase) and open the PR only when there are commits ahead of the base; with none it MUST NOT open a PR.

#### Scenario: No commits ahead of the base

- **WHEN** after the rebase `git rev-list --count origin/<base>..HEAD` is 0
- **THEN** the pipeline warns "no commits ahead" and ends without opening a PR

#### Scenario: PR creation retried

- **WHEN** the first attempt to open the PR fails
- **THEN** the pipeline retries up to 3 attempts, 5 seconds apart, and then posts the evidence reports as comments

#### Scenario: Dry run

- **WHEN** the pipeline runs with `--skip-pr`
- **THEN** changes are committed locally, nothing is pushed and no PR is opened

### Requirement: Interactive pause between agents

With `--interactive` and an interactive terminal, after each agent the pipeline SHALL ask whether to continue to the next agent or abort, and MUST fail with "pipeline aborted by operator" when the operator aborts.

#### Scenario: Abort after the architect

- **WHEN** the operator picks "Abort pipeline" after the architect
- **THEN** the pipeline ends with an error without running the following agents

## Uncertainties

- Blocking and non-blocking agents: `CLAUDE.md` lists seven non-blocking agents without `infrastructure`; the code includes `infrastructure`.
- Commit, rebase and PR at the end: `CLAUDE.md` says a rebase conflict makes the pipeline fail; the code aborts the rebase and opens the PR without rebasing.
- Commit, rebase and PR at the end: because the pipeline commit uses `--allow-empty`, the count is normally at least 1, so a PR may be opened with only the empty commit; the zero case depends on the rebase dropping the empty commit, which was not verified.
