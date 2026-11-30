# configuration Specification

## Purpose

How `wisp` loads its configuration from `.env` files, environment variables and CLI flags, with defaults and per-agent overrides (`src/config.rs`).

## Requirements

### Requirement: .env load order

`Config::load` SHALL load the `.env` of the current directory first and then the `.env` of the installation root, never overwriting variables already set (`dotenvy`), so that real environment variables win over the local `.env`, which wins over the root `.env`. CLI flags SHALL be applied on top in `src/main.rs`.

#### Scenario: Local .env wins over the global one

- **WHEN** `./.env` has `CLAUDE_MODEL=opus` and `~/.wisp/.env` has `CLAUDE_MODEL=sonnet`
- **THEN** the default Claude model is `opus`

### Requirement: Installation root

The installation root (where `.ai/agents/`, `.ai/skills/`, `.devenv/` and the global `.env` live) SHALL be the first directory, walking up to four levels from the executable's directory, that contains both `.ai/agents` and `.devenv/templates`; otherwise `WISP_ROOT_DIR` when set; otherwise `~/.wisp`.

#### Scenario: Installed binary

- **WHEN** the binary is `/usr/local/bin/wisp` and `WISP_ROOT_DIR` is not set
- **THEN** the installation root is `~/.wisp`

### Requirement: Defaults

Without the variables, the configuration SHALL use: `AI_PROVIDER=claude`, `LOG_DIR=./logs`, `LOG_LEVEL=info`, `PIPELINE_WORK_DIR=/tmp/coding-agents-work`, `PIPELINE_MAX_ITERATIONS=2`, `PIPELINE_MAX_PARALLEL=4`, `DEFAULT_BASE_BRANCH=main`, `USE_DEVCONTAINER=true`, `WISP_REUSE_DEVCONTAINER=false`, `CLAUDE_MODEL=sonnet`, `CLAUDE_ALLOWED_TOOLS=Edit,Write,Bash,Read,MultiEdit`, `GEMINI_MODEL=gemini-2.5-pro` and `EVIDENCE_AGENTS=tester,performance,secops,dependency,infrastructure,devops`.

#### Scenario: No .env

- **WHEN** no `.env` exists and no variable is set
- **THEN** `wisp pipeline` uses Claude with `sonnet`, a budget of 2 iterations and `/tmp/coding-agents-work`

### Requirement: Boolean and empty values

Boolean variables SHALL be true only for `true`, `1` or `yes`; empty variables MUST be treated as unset.

#### Scenario: Boolean with another value

- **WHEN** `USE_DEVCONTAINER=on`
- **THEN** the value is false and the pipeline runs without a Dev Container

### Requirement: Per-agent model

Each agent's model SHALL be `<AGENT>_MODEL` (for example `DEVELOPER_MODEL`) when set for one of the 14 default agents, and otherwise the active provider's default model (`CLAUDE_MODEL` or `GEMINI_MODEL`).

#### Scenario: Architect override

- **WHEN** `ARCHITECT_MODEL=opus` and the provider is Claude with `CLAUDE_MODEL=sonnet`
- **THEN** the architect runs with `opus` and the other agents with `sonnet`

### Requirement: Per-agent iteration budget

An agent's iteration budget in a pipeline SHALL be resolved in this order: the manifest's `agent_max_iterations`, then `<AGENT>_MAX_ITERATIONS` from the environment, then the pipeline default (the manifest's `max_iterations`, otherwise `--max-iterations`/`PIPELINE_MAX_ITERATIONS`); a resolved value of 0 MUST fall back to the pipeline default (`src/pipeline/runner.rs`, `run_agent_sequence`).

#### Scenario: Manifest wins over environment

- **WHEN** the manifest sets `agent_max_iterations.developer = 5` and the environment has `DEVELOPER_MAX_ITERATIONS=3`
- **THEN** the developer's budget is 5 iterations

### Requirement: Context file per provider

The project context file name SHALL be `CLAUDE.md` with the Claude provider and `GEMINI.md` with Gemini.

#### Scenario: Gemini

- **WHEN** the provider is `gemini` and the pipeline gets `--context`
- **THEN** the assembled context is written to `GEMINI.md` in the clone

## Uncertainties

- Installation root: the repository keeps prompts in `agents/` and templates in `templates/`, not in `.ai/agents` and `.devenv/templates`; when running from source, the root falls back to `WISP_ROOT_DIR` or `~/.wisp` unless those paths are created locally.
- Defaults: `UPDATE_PROJECT_CONTEXT` and `PIPELINE_CLEANUP` are read but not used anywhere.
