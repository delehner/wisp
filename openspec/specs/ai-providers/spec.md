# ai-providers Specification

## Purpose

Abstraction over the supported AI CLIs (Claude Code and Gemini CLI): headless run arguments, session extraction and validation (`src/provider/`).

## Requirements

### Requirement: Supported providers

`wisp` SHALL support exactly the providers `claude` (CLI `claude`, context `CLAUDE.md`, npm package `@anthropic-ai/claude-code@latest`) and `gemini` (CLI `gemini`, context `GEMINI.md`), chosen by `create_provider` from the configuration.

#### Scenario: Invalid provider

- **WHEN** the user runs `wisp --provider openai pipeline ...`
- **THEN** the CLI rejects the value and lists `claude` and `gemini` as valid

### Requirement: Claude Code arguments

The Claude provider SHALL call `claude -p <prompt> --model <model> --dangerously-skip-permissions --output-format <format>`, adding `--resume <id>` when there is a session, `--allowedTools <list>` when the list is not empty, and `--verbose` when verbose mode is on or the format is `stream-json`. `<prompt>` SHALL be the inline continuation text when present, and otherwise the path of the prompt file.

#### Scenario: Resumed iteration

- **WHEN** the developer's second iteration runs with session `abc`
- **THEN** the arguments include `--resume abc`, `--output-format stream-json` and `--verbose`

### Requirement: Gemini CLI arguments

The Gemini provider SHALL call `gemini -p <prompt> --model <model> --yolo --output-format <format>`, adding `--resume <id>` when there is a session.

#### Scenario: Gemini with the default model

- **WHEN** the provider is `gemini` and `GEMINI_MODEL` is not set
- **THEN** the CLI is called with `--model gemini-2.5-pro --yolo`

### Requirement: Session ID extraction

Each provider SHALL extract the session ID from the JSONL output lines (the first non-empty `session_id` for Claude; `sessionId` or `session_id` for Gemini) so the next iteration can resume it.

#### Scenario: Session in the JSONL

- **WHEN** an iteration's JSONL output contains a session ID
- **THEN** the ID is written to that iteration's `.session` file

### Requirement: Provider CLI installed

`validate_cli` MUST fail with the instruction `npm install -g <package>` when the provider CLI is not on `PATH`; inside the Dev Container, the pipeline MUST fail when `command -v <cli>` does not find the CLI.

#### Scenario: Claude missing in the container

- **WHEN** the Dev Container image has no `claude`
- **THEN** the pipeline fails saying the CLI must be installed in the Dockerfile with `npm install -g`

## Uncertainties

- Claude Code arguments: on the first iteration `-p` receives the path of `.pipeline/prompt-<agent>.md`, not its content; the model has to read the file.
