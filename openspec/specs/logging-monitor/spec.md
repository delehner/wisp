# logging-monitor Specification

## Purpose

Logs produced by pipelines and agents, and the commands that read them: `wisp monitor` and `wisp logs` (`src/logging/`, `src/pipeline/agent.rs`, `src/pipeline/runner.rs`).

## Requirements

### Requirement: Per-pipeline log directory

Each pipeline SHALL write its logs to `<LOG_DIR>/<repository>__<prd-slug>__<nanoseconds>/`, and each agent iteration SHALL produce `<agent>_iteration_<n>.jsonl` (raw provider events), `<agent>_iteration_<n>.log` (formatted), `<agent>_iteration_<n>.stderr.log` and, when a session ID is known, `<agent>_iteration_<n>.session`. Process logs SHALL go through `tracing` with the level from `LOG_LEVEL` (default `info`).

#### Scenario: Developer's first iteration

- **WHEN** the developer runs its first iteration in a pipeline for repository `app`
- **THEN** `logs/app__<slug>__<n>/developer_iteration_1.jsonl` and `developer_iteration_1.log` exist

### Requirement: monitor tails logs

`wisp monitor` SHALL tail the `.log` files (or `.jsonl` files with `--raw`, formatted for reading) directly inside `--log-dir` (default `./logs`, `LOG_DIR`), optionally only those starting with `<agent>_` (`--agent`), pick up new files as they are created, prefix each line with its file, and stop on Ctrl+C. It SHALL create the directory when missing.

#### Scenario: Filter by agent

- **WHEN** the user runs `wisp monitor --log-dir logs/app__x__1 --agent tester`
- **THEN** only `tester_*.log` files are shown

### Requirement: monitor lists sessions

`wisp monitor --sessions` SHALL list each non-empty `.session` file in the log directory as `<file stem>: <session id>`, or print "No resumable sessions found." when there are none.

#### Scenario: No sessions

- **WHEN** the log directory has no `.session` files
- **THEN** the command prints "No resumable sessions found."

### Requirement: logs formats a JSONL file

`wisp logs <file>` SHALL format a raw `.jsonl` log for reading, detecting the provider from the file's lines (falling back to the configured provider) and truncating tool inputs and results to `--truncate` characters (default 500) without splitting multi-byte characters.

#### Scenario: Claude log

- **WHEN** the user runs `wisp logs logs/app__x__1/developer_iteration_1.jsonl`
- **THEN** assistant text, thinking and tool calls are printed in readable form

## Uncertainties

- monitor tails logs: the watch is not recursive, while pipelines write to per-pipeline subdirectories; `wisp monitor --log-dir ./logs` only sees files directly in `./logs` unless pointed at a pipeline subdirectory.
