# vscode-extension Specification

## Purpose

The `wisp-ai` VS Code extension (publisher `delehner`): runs the `wisp` CLI from the Command Palette and an Explorer sidebar, with streamed output and a status bar (`vscode-extension/`).

## Requirements

### Requirement: Binary resolution

The extension SHALL use the machine-scoped `wisp.binaryPath` setting when set, otherwise the first `wisp` found on `PATH`; when none is found it SHALL offer to open the install instructions and MUST NOT run anything. Workspace settings MUST NOT override `wisp.binaryPath`.

#### Scenario: CLI not installed

- **WHEN** no `wisp` is on `PATH` and `wisp.binaryPath` is empty
- **THEN** the extension shows "The wisp CLI was not found. Install it?" and does not start a process

### Requirement: Commands mapped to the CLI

The extension SHALL contribute palette commands for orchestrate, pipeline, run, generate PRDs, generate context, monitor, install skills, update, show version, stop pipeline and show output, collecting arguments with pickers and inputs (manifests from `**/.devenv/manifests/*.json`, PRDs from `**/.devenv/prds/**/*.md`) and spawning the CLI with an argument array, never through a shell string. It SHALL load the `.env` of the working directory into the child process environment.

#### Scenario: Orchestrate from the palette

- **WHEN** the user runs "Wisp AI: Orchestrate Manifest" and picks a manifest
- **THEN** the extension spawns `wisp orchestrate --manifest <path>` with the arguments as an array

### Requirement: One run at a time

The extension MUST refuse to start a new CLI run while another is running, showing "A Wisp AI pipeline is already running."; "Wisp AI: Stop Pipeline" SHALL send SIGTERM to the running process.

#### Scenario: Second run

- **WHEN** a pipeline is running and the user starts another command
- **THEN** a warning is shown and nothing new is started

### Requirement: Output and status bar

Each run SHALL stream into the "Wisp AI" log output channel with a header (`▶ wisp <args>`) and a footer (exit status and elapsed time), classifying each line as error, warn, debug or info; the status bar SHALL show a running state during a run and idle otherwise.

#### Scenario: Failed run

- **WHEN** the CLI exits with a non-zero code
- **THEN** the output channel footer shows the exit status and the status bar goes back to idle

### Requirement: Explorer sidebar

The "Wisp AI Explorer" view SHALL list manifests (with their epics and subtasks) and PRDs (with their status), refresh within 500 ms when matching files are created, deleted or renamed, show an error node for invalid manifest JSON, and offer inline and context actions: orchestrate a manifest or a single epic, run a pipeline for a subtask or PRD, generate PRDs or context, install or update the CLI with Homebrew, download wisp assets, configure the environment and clear the work directory.

#### Scenario: Invalid manifest

- **WHEN** a file in `.devenv/manifests/` is not valid JSON
- **THEN** the tree shows an "Invalid JSON" node instead of failing

### Requirement: Setup helpers

"Install CLI (Homebrew)" and "Update CLI (Homebrew)" SHALL run `brew tap delehner/tap && brew install wisp` and `brew upgrade wisp` in a new terminal on macOS and Linux, and only warn on other platforms. "Configure Environment" SHALL edit one variable at a time in `~/.wisp/.env`. "Download Wisp assets" SHALL extract agents, skills, Dev Container and templates from the `main` zip of `delehner/wisp` into the workspace and add those paths to `.gitignore`.

#### Scenario: Homebrew on Windows

- **WHEN** the user runs "Install CLI (Homebrew)" on Windows
- **THEN** the extension only shows a warning pointing to the install script

### Requirement: Clear work directory

"Clear Work Directory" SHALL, after a modal confirmation, delete `<PIPELINE_WORK_DIR or /tmp/coding-agents-work>/epics/` and recreate it empty.

#### Scenario: Clear an empty work directory

- **WHEN** `<work_dir>/epics/` does not exist or is empty
- **THEN** the extension says the work directory is already empty and deletes nothing
