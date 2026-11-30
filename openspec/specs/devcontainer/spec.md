# devcontainer Specification

## Purpose

Lifecycle of the Dev Container where agents run: provisioning the configuration into the clone, `devcontainer up`, running the provider CLI inside, and cleanup (`src/pipeline/devcontainer.rs`, `src/pipeline/runner.rs`).

## Requirements

### Requirement: Dev Container is on by default

Agents SHALL run inside a Dev Container in `wisp pipeline` and `wisp orchestrate` unless `USE_DEVCONTAINER` is false or `wisp pipeline --no-devcontainer` is given; `wisp run` and `wisp generate` SHALL NOT use a Dev Container.

#### Scenario: Default pipeline

- **WHEN** `wisp pipeline` runs with the default configuration
- **THEN** each agent runs through `devcontainer exec`

### Requirement: Configuration provisioning

When the clone has no `.devenv/.devcontainer/agent/devcontainer.json`, the pipeline SHALL copy the agent Dev Container folder from the manifest's most specific `devcontainer` (repository, then subtask, then epic, then manifest; either a folder containing `devcontainer.json` or that file itself), and otherwise from `<installation root>/.devenv/.devcontainer/agent/`. When neither exists, it SHALL warn to run `wisp install agents`. A configuration already present in the clone SHALL be kept.

#### Scenario: Repository override

- **WHEN** a manifest repository sets `"devcontainer": "containers/node"` with a `devcontainer.json` inside
- **THEN** that folder is copied to `.devenv/.devcontainer/agent/` in the clone

### Requirement: One container per agent by default

By default each agent SHALL get a fresh container (started before it, stopped after it); with `--reuse-devcontainer` or `WISP_REUSE_DEVCONTAINER=true`, one container SHALL be shared by all agents of the pipeline. `devcontainer up` calls SHALL be serialized across the whole process (one at a time). A missing configuration file MUST fail the start.

#### Scenario: Reuse

- **WHEN** a pipeline with 14 agents runs with `--reuse-devcontainer`
- **THEN** `devcontainer up` runs once for the pipeline

### Requirement: Provider CLI checked in the container

After starting a container, the pipeline MUST check `command -v <provider-cli>` inside it and fail, stopping the container, when the CLI is missing.

#### Scenario: Image without the CLI

- **WHEN** the container has no `claude`
- **THEN** the pipeline fails and the container is stopped and removed

### Requirement: Paths rewritten for the container

Provider CLI arguments that are absolute paths under the host clone SHALL be rewritten to the container's `remoteWorkspaceFolder`, and the prompt SHALL tell the agent to use the container root for file tools.

#### Scenario: Prompt file path

- **WHEN** the prompt file is `<host clone>/.pipeline/prompt-developer.md`
- **THEN** the CLI inside the container receives `<remoteWorkspaceFolder>/.pipeline/prompt-developer.md`

### Requirement: Cleanup

Stopping a container SHALL run `docker stop` and `docker rm` on it; a container dropped without an explicit stop SHALL log a warning that it may be orphaned.

#### Scenario: Agent finished

- **WHEN** an agent ends in per-agent container mode
- **THEN** its container is stopped and removed before the next agent starts
