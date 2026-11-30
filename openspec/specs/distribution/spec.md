# distribution Specification

## Purpose

How `wisp` and its extension reach users: release builds on tags, the install script and the Homebrew formula (`.github/workflows/release.yml`, `.github/workflows/publish-vscode.yml`, `scripts/install.sh`, `scripts/update-homebrew-formula.sh`). Releases themselves are cut by the `release-manager` agent.

## Requirements

### Requirement: Release on version tags

Pushing a tag matching `v[0-9]*` SHALL build release binaries for `x86_64-apple-darwin`, `aarch64-apple-darwin`, `x86_64-unknown-linux-gnu` and `aarch64-unknown-linux-gnu`, attach them to a GitHub Release, and update `Formula/wisp.rb` in `delehner/homebrew-tap` with `scripts/update-homebrew-formula.sh`.

#### Scenario: Tag v0.3.0

- **WHEN** the tag `v0.3.0` is pushed
- **THEN** a GitHub Release `v0.3.0` has the four binaries and the tap's formula points to that version

### Requirement: Size-optimized release profile

The release profile SHALL use `opt-level = "z"`, `lto = true`, `codegen-units = 1` and `strip = true` (`Cargo.toml`).

#### Scenario: Release build

- **WHEN** `cargo build --release` runs
- **THEN** the binary is built with those settings

### Requirement: Install script

`scripts/install.sh` SHALL detect the OS and architecture with `uname`, fail on unsupported ones, install the latest release (or `--version <tag>`) into `/usr/local/bin` (or `--dir`), and support uninstalling the binary.

#### Scenario: Unsupported OS

- **WHEN** the script runs on an OS other than macOS or Linux
- **THEN** it prints "Unsupported OS" and exits with code 1

### Requirement: Extension publishing

The VS Code extension SHALL be packaged and published to the Marketplace by `.github/workflows/publish-vscode.yml` on `vscode-v*` tags whose commit touches `vscode-extension/`, as a pre-release when the extension's minor version is odd.

#### Scenario: Odd minor version

- **WHEN** the extension version is `0.1.13`
- **THEN** it is published as a pre-release

## Uncertainties

- Extension publishing: the pre-release rule comes from comments in `publish-vscode.yml`; the gating job was not reviewed line by line during the bootstrap.
