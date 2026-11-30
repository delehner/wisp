# cli-commands Specification

## Purpose

Surface of the `wisp` CLI: subcommands, global flags and defaults, defined with `clap` in `src/cli.rs` and dispatched in `src/main.rs`.

## Requirements

### Requirement: Available subcommands

The CLI SHALL expose the subcommands `orchestrate`, `pipeline`, `run`, `generate prd`, `generate context`, `monitor`, `logs`, `install skills`, `install agents` and `update`, plus `--version` and `--help` (`src/cli.rs`, enum `Commands`).

#### Scenario: CLI help

- **WHEN** the user runs `wisp --help`
- **THEN** the output lists `orchestrate`, `pipeline`, `run`, `generate`, `monitor`, `logs`, `install` and `update`

### Requirement: Provider chosen by a global flag

The global `--provider` flag SHALL accept `claude` or `gemini`, defaulting to `claude` and reading `AI_PROVIDER`, and its value MUST take precedence over the value loaded from `.env` (`src/main.rs`: `config.provider = cli.provider`).

#### Scenario: Provider from the flag

- **WHEN** `.env` has `AI_PROVIDER=claude` and the user runs `wisp --provider gemini pipeline ...`
- **THEN** the pipeline uses the Gemini CLI

### Requirement: orchestrate flags and defaults

`wisp orchestrate` SHALL require `--manifest <file>` and accept `--sequential`, `--sequential-epics`, `--max-parallel` (default 4), `--skip-pr`, `--interactive`, `--epic <n>` (1-based, alias `--order`), `--agents a,b,c`, `--max-iterations` (default 2), `--work-dir` (default `/tmp/coding-agents-work`), `--evidence-agents`, `--verbose-logs` and `--reuse-devcontainer`. An `--epic` value of 0 or greater than the number of epics MUST fail with "epic N out of range".

#### Scenario: Single epic

- **WHEN** the user runs `wisp orchestrate --manifest m.json --epic 2`
- **THEN** only the second epic of the manifest runs

#### Scenario: Epic out of range

- **WHEN** the manifest has two epics and the user passes `--epic 3`
- **THEN** the command fails with "epic 3 out of range (manifest has 2 epics)"

### Requirement: pipeline flags and defaults

`wisp pipeline` SHALL require `--prd` and `--repo` and accept `--branch` (default `main`, `DEFAULT_BASE_BRANCH`), `--context`, `--skip-pr`, `--no-devcontainer`, `--interactive`, `--agents`, `--max-iterations` (default 2), `--work-dir`, `--stack-on <branch>`, `--evidence-agents`, `--verbose-logs` and `--reuse-devcontainer`. Without `--agents`, it SHALL use the 14 default agents (`DEFAULT_AGENTS`).

#### Scenario: Pipeline without Dev Container

- **WHEN** the user runs `wisp pipeline --prd p.md --repo <url> --no-devcontainer`
- **THEN** the agents run directly on the host, without `devcontainer up`

### Requirement: Single agent run

`wisp run` SHALL require `--agent`, `--workdir` and `--prd`, accept `--max-iterations`, `--previous-agents`, `--verbose-logs`, `--interactive` and `--model`, run that agent's Ralph Loop in the given directory without a Dev Container, write logs under `<LOG_DIR>/single__<agent>__<prd-slug>__<nanos>/`, and MUST exit with code 1 when the outcome is `MaxIterationsReached` or `Failed`.

#### Scenario: Agent does not complete

- **WHEN** `wisp run --agent developer ...` exhausts its iterations without `## Status: COMPLETED`
- **THEN** the process exits with code 1

### Requirement: update does not self-update

`wisp update` SHALL only log that self-update is not implemented yet and suggest reinstalling (`cargo install wisp` or the install script); it MUST NOT download or replace the binary, and SHALL exit successfully.

#### Scenario: Run update

- **WHEN** the user runs `wisp update`
- **THEN** the CLI logs "self-update not yet implemented" and exits with code 0 without touching the binary

### Requirement: Global follow flag has no effect

The global `--follow <agent>` flag SHALL be accepted by the CLI without error.

#### Scenario: follow flag

- **WHEN** the user runs `wisp --follow developer pipeline ...`
- **THEN** the command is accepted and behaves as without the flag

## Uncertainties

- Single agent run: the per-agent iteration override from the environment is only used when `--max-iterations` is exactly 10 (`src/main.rs`); since the flag defaults to 2, the flag value always wins in practice. The `--model` flag is accepted but never read in `src/main.rs`.
- update does not self-update: `CLAUDE.md`, the README and the extension describe `wisp update` as a self-update; the current code does not do that.
- Global follow flag has no effect: no code reads `cli.follow`; the flag currently has no effect.
