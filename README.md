# Claude Code Engineering Harness

A governed, testable, multi-agent configuration for [Claude Code](https://docs.anthropic.com/en/docs/claude-code) (`~/.claude`), engineered to turn an AI coding assistant into a disciplined daily workflow across multiple repositories while keeping employer context and secrets strictly out of version control.

For the full operator's guide, design rationale, and day-to-day flows, see [`HOW-TO.md`](HOW-TO.md).

## Why This Exists

Out-of-the-box coding agents rely on prose instructions that drift under load, silently skip checks, or risk destructive commands across repositories. This harness applies standard software engineering practices to agent configuration:

- **Deterministic guardrails over polite reminders:** Safety rules, secret-file boundaries, append-only git history, and checkout isolation are enforced in executable `PreToolUse` hooks—not prompt wording.
- **Publishable separation of method and context:** An allowlist `.gitignore` tracks generic agents, skills, hooks, and evals while excluding per-repo knowledge (`repos/<project>/PROJECT.md`) and machine/employer identity (`identity.json`).
- **Measured, not guessed:** Hook behavior is pinned by 7 mutation-tested regression suites (~197 cases), skill triggering is verified via ablation evals, and monthly setup audits read raw session transcripts rather than relying on recall.

## Architecture Overview

| Component | Location | What It Does |
| --- | --- | --- |
| **Specialist Subagents (7)** | `agents/` | 4 structurally read-only agents (`explorer`, `reviewer`, `architect`, `qa-engineer`) + 3 opt-in write agents (`rails-engineer`, `java-engineer`, `frontend-engineer`) that return uncommitted diffs for review. |
| **Deterministic Hooks (8)** | `hooks/` | `PreToolUse` / `PostToolUse` / `Stop` / `UserPromptSubmit` scripts enforcing destructive-command denies, append-only git history, employer publish-leak checks, secret read/write blocks, parallel-checkout isolation (`agent_clone_boundary.rb`), subagent shell restrictions, and response-length telemetry. |
| **Skills (12) & Commands (2)** | `skills/`, `commands/` | Reusable workflows including `/ticket-plan`, `/pre-pr`, `/pr-review`, `/pr-description`, `/ci-check`, `/review-queue`, `/pre-deploy`, `/commit`, `/comments`, `/next`, `/new-ticket`, `/rails-lens`, plus transcript-driven `/worklog` and `/setup-review`. |
| **Eval & Test Harnesses** | `bin/`, `evals/`, `hooks/lib/` | `bin/test-hooks` (7 table-driven bash regression matrices), `bin/lint-assets` (frontmatter validator), and `bin/run-evals` (sandboxed `claude plugin eval` runner with ablation baselines and dual-grader negative cases). |
| **Multi-Agent Workflows** | `workflows/` | Deterministic parallel fan-out scripts such as `flaky-test-hunter.js`, which runs suspect specs across isolated runs and classifies them as `stable`, `flaky`, or `failing`. |
| **Telemetry & Setup CLIs** | `bin/` | `claude-usage` (delegation and dead-weight audit), `claude-prompts` (repeated manual asks and correction themes), `pr-diff-lines`, `bootstrap`, and `link-personal-claude`. |

## Quick Start

```bash
git clone https://github.com/ChristopherBrum/claude-setup.git ~/.claude
cp ~/.claude/identity.example.json ~/.claude/identity.json   # fill in your tracker/git metadata
~/.claude/bin/bootstrap                                      # symlink per-project layers into checkouts
```

## Verification

```bash
# Run all 7 hook regression suites (~197 cases)
~/.claude/bin/test-hooks

# Validate agent, skill, and command frontmatter
~/.claude/bin/lint-assets

# Run skill-triggering evals in a clean sandbox bundle (requires Claude CLI auth)
~/.claude/bin/run-evals
```

## Repository Layout

```text
~/.claude/
├── README.md              # overview (this file)
├── HOW-TO.md              # full operator's guide and design notes
├── CLAUDE.md              # cross-project instructions, length budgets, delegation policy
├── settings.json          # hooks, tool permissions, plugins, auto mode
├── identity.example.json  # schema for gitignored identity.json
├── .gitignore             # allowlist keeping transcripts, secrets, and employer context out
├── agents/                # 7 stack-agnostic specialist subagents
├── skills/                # 12 model- or user-invocable workflows
├── commands/              # 2 explicit-only commands (/worklog, /setup-review)
├── hooks/                 # 8 guardrail scripts + lib/ shared rules & regression matrices
├── evals/                 # trigger & no-trigger eval cases for skills
├── workflows/             # saved multi-agent orchestrations
└── bin/                   # test runners, linters, transcript analyzers, bootstrap scripts
```
