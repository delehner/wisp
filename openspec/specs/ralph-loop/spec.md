# ralph-loop Specification

## Purpose

The Ralph Loop: running one agent iteratively until it marks its progress file as completed, with prompt assembly, session resume, stall detection and iteration limits (`src/pipeline/agent.rs`).

## Requirements

### Requirement: Completion through the progress file

An agent SHALL be considered completed when `.agent-progress/<agent>.md` has a heading line (starting with `##`) containing `STATUS` and `COMPLETED` and not containing `IN_PROGRESS`, case-insensitively; and blocked when it has a heading line containing `STATUS` and `BLOCKED`. Before each iteration, a completed agent SHALL return `Completed` without running the CLI, and a blocked agent MUST return `Failed`.

#### Scenario: Marked completed

- **WHEN** the developer's progress file contains the line `## Status: COMPLETED`
- **THEN** the developer's loop ends with `Completed`

#### Scenario: Marked blocked

- **WHEN** the progress file contains `## Status: BLOCKED`
- **THEN** the loop ends with `Failed("progress file has ## Status: BLOCKED")`

### Requirement: Iteration limit and extension for blocking agents

The configured budget SHALL be at least 1. Non-blocking agents SHALL run at most the configured budget; blocking agents SHALL be allowed to continue past it up to a hard cap of `clamp(budget × 4, 24, 128)` iterations, with the prompt flagging the extension phase and the final iteration. When the cap is exhausted without completion, the outcome SHALL be `MaxIterationsReached`. The loop SHALL wait 2 seconds between iterations.

#### Scenario: Developer with budget 2

- **WHEN** the developer (blocking) has a budget of 2 and does not complete
- **THEN** the loop runs up to 24 iterations before returning `MaxIterationsReached`

#### Scenario: Designer with budget 2

- **WHEN** the designer (non-blocking) has a budget of 2 and does not complete
- **THEN** the loop stops after the second iteration with `MaxIterationsReached`

### Requirement: Full prompt assembly

On the first iteration (and on iterations without a session to resume), the prompt SHALL be written to `.pipeline/prompt-<agent>.md` with, in this order and only when present: the base system and agent prompts from `<root>/.ai/agents/`, the PRD, previous agents' progress, the agent's own progress, the PRD's architecture and design documents, the project context file, and an "Iteration Context" block (budget, iteration, hard cap, agent, repository root for absolute paths).

#### Scenario: Tester prompt

- **WHEN** the tester runs after architect and developer
- **THEN** the prompt includes a "Previous Agents' Progress" section with both agents' progress

### Requirement: Session resume from the second iteration

From the second iteration on, when `<agent>_iteration_<n-1>.session` exists in the log directory, the loop SHALL call the CLI with `--resume <id>` and a short inline continuation prompt (not a file path); without that file it SHALL warn and cold-start with the full prompt. After each iteration, the session ID extracted from the JSONL (or, failing that, the resumed one) SHALL be written to `<agent>_iteration_<n>.session`.

#### Scenario: Second iteration with a session

- **WHEN** the first iteration wrote `developer_iteration_1.session`
- **THEN** the second iteration runs the CLI with `--resume` and the text "Ralph loop — continue this session"

### Requirement: Stall detection

When the progress file does not change (ignoring `\r` and surrounding whitespace) for 2 consecutive iterations, the loop MUST return `Failed` with a "Ralph stall" message explaining how to update the progress file.

#### Scenario: Agent that only reads

- **WHEN** two consecutive iterations end without changing `.agent-progress/reviewer.md`
- **THEN** the reviewer's loop ends with `Failed` citing "Ralph stall"

### Requirement: Fatal provider failures

When the CLI exits with a non-zero code, the loop SHALL log its stderr (up to 2000 characters) and the tail of the JSONL, and MUST return `Failed` immediately, without further iterations, when it detects a Claude authentication failure inside the container, a Claude usage limit, or a missing provider CLI.

#### Scenario: No credentials in the container

- **WHEN** Claude Code inside the container fails for lack of authentication
- **THEN** the loop ends with `Failed` and the message says to set `ANTHROPIC_API_KEY` or `CLAUDE_CODE_OAUTH_TOKEN` in `.env`

### Requirement: Interactive pause between iterations

With interactive mode and an interactive terminal, after each iteration that did not complete the loop SHALL offer to continue, skip the agent (`Skipped`) or abort (`Failed("aborted by operator")`).

#### Scenario: Skip an agent

- **WHEN** the operator picks "Skip this agent"
- **THEN** the loop returns `Skipped` and the pipeline moves on to the next agent
