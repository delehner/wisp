# context-and-generation Specification

## Purpose

PRD metadata parsing, assembly of per-repository context skills into `CLAUDE.md`/`GEMINI.md`, and the generators `wisp generate prd` and `wisp generate context` (`src/prd/mod.rs`, `src/context/mod.rs`, `src/main.rs`).

## Requirements

### Requirement: PRD metadata

A PRD SHALL be a Markdown file whose title is its first `# ` heading (falling back to the file stem) and whose metadata are blockquote lines `> **Field**: value`: `Status` (`Draft`, `Ready`, `In Progress`/`in_progress`/`inprogress`, `Done`, case-insensitive; anything else is `Unknown`), `Working Branch` (optional) and `Priority` (default `P2`). The PRD slug SHALL be the title lowercased with runs of non-alphanumeric characters replaced by a single `-`.

#### Scenario: Done PRD

- **WHEN** the PRD has `> **Status**: done`
- **THEN** the PRD is considered done and pipelines skip it

### Requirement: Context assembly

Given a context directory, `assemble_skills` SHALL read its `.md` files in the order overview, architecture, conventions, components, api, database, testing, build-deploy, environment, integrations, then the rest alphabetically, strip YAML front matter and join them with `\n---\n\n`. A file path SHALL be used as is; a missing path MUST fail; a directory without `.md` files SHALL yield `<!-- No context skills found -->`.

#### Scenario: Canonical order

- **WHEN** the context directory has `testing.md`, `overview.md` and `zeta.md`
- **THEN** the assembled context is overview, then testing, then zeta

### Requirement: generate prd

`wisp generate prd` SHALL read the description from `--description`, a TTY prompt or stdin (failing when empty), normalize `--manifest` to `.json`, and run the provider CLI once with `_base-system.md`, `prd-generator/prompt.md`, the description and each `--repo` with its positional `--context`. It MUST fail when the CLI exits non-zero or the manifest was not written; on success it SHALL validate the manifest and overwrite its iteration fields from the configuration.

#### Scenario: Manifest path without extension

- **WHEN** the user runs `wisp generate prd --output prds/ --manifest manifests/app --description "..."`
- **THEN** the agent is told to write `manifests/app.json`, and that file gets `max_iterations` from the configuration

### Requirement: generate context

`wisp generate context` SHALL clone or update `--repo` under `<work_dir>/context-gen/`, build a prompt from `_base-system.md`, `context-generator/prompt.md`, the repository URL and the absolute `--output` path, run the provider CLI once inside the clone, and MUST fail when the CLI exits non-zero.

#### Scenario: Generate context skills

- **WHEN** the user runs `wisp generate context --repo <url> --output contexts/app`
- **THEN** the agent runs in the clone and is told to write the skills to the absolute path of `contexts/app`
