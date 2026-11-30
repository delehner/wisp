# manifest-orchestration Specification

## Purpose

The JSON manifest format and how `wisp orchestrate` runs it: epics, subtasks (PRDs), repositories, parallelism, waves and branch stacking (`src/manifest/mod.rs`, `src/pipeline/orchestrator.rs`, `schemas/manifest.schema.json`).

## Requirements

### Requirement: Manifest format

The manifest SHALL be a JSON object with `epics` (alias `orders`), each epic with `subtasks` (alias `prds`), each subtask with `prd` and `repositories`, and each repository with `url`; a manifest without these MUST fail with a parse error. The optional fields SHALL be the ones in `schemas/manifest.schema.json`; a repository's `branch` defaults to `main`.

#### Scenario: Optional fields

- **WHEN** the manifest sets `max_iterations`, `agent_max_iterations` and `devcontainer`, an epic sets `name`, a subtask sets `agents` and a repository sets `branch` and `context`
- **THEN** the manifest is accepted and those values are used

#### Scenario: Legacy aliases

- **WHEN** the manifest uses `orders` and `prds` instead of `epics` and `subtasks`
- **THEN** it is accepted with the same meaning

#### Scenario: Repository without url

- **WHEN** a repository entry has no `url`
- **THEN** `wisp orchestrate` fails with "failed to parse manifest"

### Requirement: Relative paths

Relative `prd`, `context` and `devcontainer` paths in the manifest SHALL be resolved against the current directory `wisp` is invoked from, not against the manifest's directory (`Manifest::load`).

#### Scenario: Run from the project root

- **WHEN** `.devenv/manifests/m.json` has `"prd": ".devenv/prds/a.md"` and the user runs `wisp` from the project root
- **THEN** the PRD read is `<root>/.devenv/prds/a.md`

### Requirement: Epics run in parallel by default

With more than one epic selected, epics SHALL run in parallel, each with isolated clones under `<work_dir>/epics/<3-digit index>/`; with `--sequential` or `--sequential-epics` they SHALL run one after another sharing `<work_dir>`. If any epic fails, the command MUST end with an error listing the failed epics, after waiting for the others.

#### Scenario: Two epics

- **WHEN** the manifest has two epics and the user runs `wisp orchestrate --manifest m.json`
- **THEN** both epics run concurrently, with clones in `<work_dir>/epics/000/` and `<work_dir>/epics/001/`

### Requirement: Subtasks in order within an epic

Within an epic, subtasks SHALL run in manifest order, one after another; the repositories of one subtask SHALL run in parallel, bounded by a global semaphore of `--max-parallel` pipelines (minimum 1), except with `--sequential`, where they run serially. A failed unit MUST fail its epic after the other units of the same step finish.

#### Scenario: Parallelism limit

- **WHEN** a subtask has six distinct repositories and `--max-parallel 2`
- **THEN** at most two pipelines run at the same time

### Requirement: Agents per work unit

The agent list of each subtask × repository SHALL be the subtask's `agents` followed by the repository's `agents` when either exists; otherwise the CLI `--agents`; otherwise the 14 default agents.

#### Scenario: Agents on the subtask

- **WHEN** the subtask sets `"agents": ["developer", "tester"]` and the repository sets none
- **THEN** that pipeline runs only developer and tester

### Requirement: Done PRDs are skipped

A subtask whose PRD has `> **Status**: Done` SHALL be skipped without running any pipeline.

#### Scenario: Done PRD

- **WHEN** a subtask's PRD has status Done
- **THEN** the orchestrator logs "skipping (done)" and moves to the next subtask

### Requirement: Waves and stacking on the same repository

When a subtask lists the same repository more than once, its units SHALL be split into waves run in sequence (the first entry of each repository in wave 1, the second in wave 2, and so on), and each unit from wave 2 on SHALL stack (`stack_on`) on the working branch of the previous unit for that repository. Across subtasks of an epic, a unit on a repository used by an earlier subtask SHALL stack on that subtask's working branch (`Working Branch` of its PRD, or `agent/<title-slug>-<date>`).

#### Scenario: Two subtasks on one repository

- **WHEN** subtask 1 and subtask 2 of an epic target the same repository
- **THEN** subtask 2's pipeline branches from subtask 1's branch and opens its PR against it

### Requirement: Push for downstream stacking

A unit whose branch will be the base of another (a later entry for the same repository in the subtask, or a later subtask of the epic on the same repository) SHALL be marked to push its branch even when there are no commits ahead of the base and the PR is skipped, unless `--skip-pr` is set.

#### Scenario: Base branch without commits

- **WHEN** the first of two subtasks on one repository ends with no commits ahead of its base
- **THEN** its branch is still pushed to `origin` so the second subtask can open a PR against it

## Uncertainties

- Relative paths: `CLAUDE.md` says paths are resolved against the manifest directory; the code resolves them against the current directory.
