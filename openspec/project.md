# wisp — project context for OpenSpec

## What it is

`wisp` is a Rust CLI (a single binary) that turns PRDs (Product Requirements Documents) into Pull Requests by orchestrating AI coding agents (Claude Code or Gemini CLI) in isolated Dev Containers. Public repository [`delehner/wisp`](https://github.com/delehner/wisp); distributed through GitHub Releases, `scripts/install.sh` and the formula in [`delehner/homebrew-tap`](https://github.com/delehner/homebrew-tap). It also ships the `wisp-ai` VS Code extension in `vscode-extension/`.

## Stack

- Rust 2021: `tokio`, `clap` (derive), `serde`/`serde_json`, `anyhow`/`thiserror`, `tracing`, `dotenvy`, `notify`, `dialoguer`, `flate2`/`tar`.
- External CLIs: `git`, `gh`, `devcontainer`, `docker`, `claude`, `gemini`.
- VS Code extension: TypeScript, esbuild, Jest (`vscode-extension/`).
- Agent prompts in `agents/` (`_base-system.md` + `<agent>/prompt.md`), skills in `skills/`, templates in `templates/`, manifest schema in `schemas/manifest.schema.json`, agent Dev Container in `.devcontainer/agent/`.

## Capability map (specs)

| Spec | Subject | Main code |
|---|---|---|
| `cli-commands` | CLI subcommands and flags | `src/cli.rs`, `src/main.rs` |
| `configuration` | `.env`, environment variables, defaults, per-agent overrides | `src/config.rs` |
| `manifest-orchestration` | Manifest, epics, parallelism, waves and stacking | `src/manifest/mod.rs`, `src/pipeline/orchestrator.rs` |
| `pipeline-runner` | One PRD × repository pipeline, from clone to PR | `src/pipeline/runner.rs`, `src/pipeline/mod.rs` |
| `ralph-loop` | Iterative agent loop, completion, session resume | `src/pipeline/agent.rs` |
| `ai-providers` | Claude Code and Gemini CLI | `src/provider/` |
| `git-integration` | Clone, branches, rebase, PR and evidence comments | `src/git/` |
| `devcontainer` | Agent Dev Container lifecycle | `src/pipeline/devcontainer.rs`, `src/pipeline/runner.rs` |
| `context-and-generation` | Context assembly, PRD parsing, `wisp generate` | `src/context/mod.rs`, `src/prd/mod.rs`, `src/main.rs` |
| `logging-monitor` | Per-iteration logs, `wisp monitor`, `wisp logs` | `src/logging/`, `src/pipeline/agent.rs` |
| `install` | `wisp install skills` and `wisp install agents` | `src/main.rs`, `src/install/agents.rs` |
| `vscode-extension` | The `wisp-ai` extension | `vscode-extension/` |
| `distribution` | Release, install script and Homebrew | `.github/workflows/release.yml`, `scripts/` |

## Repository rules (from `CLAUDE.md`)

- `cargo fmt`, `cargo clippy -- -D warnings` and `cargo test` pass before every commit; the binary builds for the four targets (macOS and Linux, x86_64 and aarch64).
- External commands only through the `src/utils.rs` helpers (`exec_streaming`, `exec_capture`); logging only with `tracing`.
- `schemas/manifest.schema.json` mirrors the structs in `src/manifest/mod.rs`.
- A new agent in `DEFAULT_AGENTS` needs fields in `AgentModelOverrides` and `AgentIterationOverrides` (`src/config.rs`).
- Releases (version, CHANGELOG, tag, Homebrew formula) belong to the `release-manager` agent.
- Common rules from Denilson's personal handbook apply (`agent/...` branches, draft PRs, Conventional Commits, ADRs 0004, 0008 and 0015).

## OpenSpec conventions here

- Artifacts in English, the language of this repository's documentation (ADR 0015); structural headings and SHALL/MUST keywords as OpenSpec requires (`openspec/config.yaml`).
- Specs describe the **current** behavior of the code (bootstrapped by reverse engineering on 2026-11-30). Where documentation diverges from the code, the spec follows the code and records the divergence in an `Uncertainty:` note.
- Pinned CLI: `npx -y @fission-ai/openspec@2.2.0`.
