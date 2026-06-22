---
name: slash-commands
description: Use when authoring or editing this workspace's slash commands in .claude/commands/
---

# Authoring Slash Commands

A command file lives at `.claude/commands/<name>.md`; the filename IS the command (`pick.md` -> `/pick`). Frontmatter carries a single `description:` line - no `allowed-tools`, no `model`. The body is imperative prose; multi-step flows use `## Step N` (or numbered `1.`) headings, plus an optional `## Arguments` and `## Verify` section.

## Core pattern: orchestrate, do not restate

Commands ORCHESTRATE. They DELEGATE durable rules to skills and dispatch heavy or noisy work to subagents. Keep the rules in the skill, not copied into the command.

- Delegate rules to a skill: name it and point at it first, e.g. `card` opens with "Use the roadmap-linear skill ... Read it first." `pick` defers claim rules to `roadmap-linear` and `delivering-linear-cards`.
- Dispatch heavy work to a subagent: `setup` runs the `scaffolder` (stack init) and `researcher` (latest versions); reviews go to `reviewer`. The command says what to dispatch; the agent does it in its own context.

## Arguments

- Use `$ARGUMENTS` when the command takes input (`nexus` reads `force`; `pick` reads `--steal <ID>`).
- Otherwise gather what you need interactively, one question at a time (`card`, `setup`).
- `mayday` is the entry ROUTER - it maps intent to the right command and delegates everything else.

## Commands vs agents (frontmatter)

Skill and command frontmatter is lean (`name`/`description`, or just `description`). Agents in `.claude/agents/` are different: they DO carry `tools:` and `model:` so they run scoped in their own context.

| Command | Purpose |
|---|---|
| `mayday` | Menu / router - map intent to the right command |
| `setup` | Bootstrap a new project from the template (dispatches `scaffolder`, `researcher`) |
| `card` | Create or update one Linear card (uses `roadmap-linear`) |
| `pick` | Claim the next ready card, parallel-safe, deliver in a worktree |
| `nexus` | Refresh the GitNexus index and report status |

## Authoring recipe

1. Create `.claude/commands/<name>.md` with frontmatter that is one `description:` line.
2. Open by naming the skill(s) that hold the rules ("Use the X skill ... Read it first") and the subagent(s) for heavy work.
3. Write imperative steps as `## Step N` or numbered bullets; add `## Arguments` only if it reads `$ARGUMENTS`.
4. Keep it terse - orchestration only, no restated rules, no emojis (a hook blocks emoji writes).
