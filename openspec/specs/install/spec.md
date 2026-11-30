# install Specification

## Purpose

Installing wisp's runtime assets: skills for IDEs (`wisp install skills`) and agent prompts, skills and the agent Dev Container template downloaded from GitHub (`wisp install agents`) (`src/main.rs`, `src/install/agents.rs`).

## Requirements

### Requirement: install skills

`wisp install skills` SHALL take skills from `<root>/.ai/skills` (or `<root>/skills`) and MUST fail when neither exists. Without `--project`, it SHALL symlink each skill into `~/.cursor/skills/` and `~/.antigravity/skills/`; with `--project <dir>`, into `<dir>/.ai/skills/`, plus `<dir>/.cursor/skills` and `<dir>/.antigravity/skills` linking to `../.ai/skills`. Existing symlinks SHALL be replaced; real directories MUST be left untouched.

#### Scenario: Project install

- **WHEN** the user runs `wisp install skills --project .`
- **THEN** `./.ai/skills/<skill>` links to each skill and `./.cursor/skills` points to `../.ai/skills`

### Requirement: install agents

`wisp install agents` SHALL download the `main` tarball of `delehner/wisp` (at most 50 MB) and extract `agents/` into the destination (default `~/.wisp/.ai/agents/`, or `--output`), `.devcontainer/agent/` into `<root>/.devenv/.devcontainer/agent/` and `skills/` into `<root>/.ai/skills/`, skipping unsafe paths. Without `--force`, existing targets SHALL first be moved to a backup (`<name>.v1`, `.v2`, ...); with `--force`, files SHALL be overwritten in place.

#### Scenario: Reinstall without force

- **WHEN** `~/.wisp/.ai/agents/` exists and the user runs `wisp install agents`
- **THEN** it is moved to `~/.wisp/.ai/agents.v1` and fresh files are extracted
