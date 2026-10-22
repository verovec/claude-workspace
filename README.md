<p align="center">
  <img src="docs/assets/logo.svg" width="120" height="120" alt="claude-workspace logo">
</p>

<h1 align="center">claude-workspace</h1>

<p align="center">
  <strong>A Claude Code only project template: clone it, run <code>/setup</code>, deliver Linear cards in parallel sessions.</strong><br>
  Commands, skills, subagents, hooks, CI and Linear wired in, GitNexus for code intelligence,
  and a claim protocol so several Claude sessions can each take a card without colliding.
</p>

<p align="center">
  <a href="#quick-start">Quick start</a> &middot;
  <a href="#how-it-works">How it works</a> &middot;
  <a href="#commands">Commands</a> &middot;
  <a href="#tech-stack">Tech stack</a> &middot;
  <a href="#documentation">Documentation</a>
</p>

<p align="center">
  <img alt="Version 5.0.0" src="https://img.shields.io/badge/version-5.0.0-2dd4bf">
  <img alt="Claude Code" src="https://img.shields.io/badge/Claude_Code-only-D97757?logo=claude&amp;logoColor=white">
  <img alt="GitNexus" src="https://img.shields.io/badge/GitNexus-code_intelligence-1f2937">
  <img alt="GitHub Actions" src="https://img.shields.io/badge/GitHub_Actions-CI-2088FF?logo=githubactions&amp;logoColor=white">
  <img alt="Terraform on AWS" src="https://img.shields.io/badge/Terraform-AWS-7B42BC?logo=terraform&amp;logoColor=white">
  <img alt="Linear" src="https://img.shields.io/badge/Linear-MCP-5E6AD2?logo=linear&amp;logoColor=white">
</p>

---

Every new project with an AI coding agent starts with the same chores: the rules the agent must
follow, the commands it can run, the CI, the link to the issue tracker. **claude-workspace** is a
monorepo project template that ships all of it for Claude Code. You clone it once per project and
run `/setup`: the wizard detaches the template remote, asks for the stack (frontend, backend,
Terraform on AWS), scaffolds a runnable skeleton under `stack/` with the official CLIs, builds the
GitNexus index, trims CI and creates the GitHub repository. The clone becomes the project.

The template is lean on purpose. `CLAUDE.md` carries only the always-on rules; skills, subagents
and hooks are pulled on demand. Code structure comes from [GitNexus](https://github.com/looptech-ai),
a local CLI and MCP server that indexes the repository into a knowledge graph (symbols, call
relationships, execution flows) and gives Claude impact analysis, symbol context and flow search.
A `SessionStart` hook keeps that index fresh in the background.

Work is delivered from Linear, one card per session, and several sessions can run at once:
`/roadmap` computes a ready queue, `/pick` claims the top card with a race-safe protocol and
delivers it in its own git worktree, `/reconcile` rebases the card branches when `main` moves.
This is the Claude-only edition: no `.cursor/`, no `.agent/`, no `AGENTS.md`. The multi-IDE twin
for Cursor and Antigravity is [`agent-factory`](https://github.com/verovec/agent-factory).

## Quick start

**Prerequisites:** `git`, the GitHub CLI authenticated (`gh auth status`), Node.js with `npx`,
Claude Code, and two API keys exported in your shell: `GITHUB_TOKEN` (repo scope) and
`LINEAR_API_KEY`. `.mcp.json` references them as `${VAR}`, so no secret is ever written to a
tracked file. GitNexus is optional but recommended.

```bash
git clone git@github.com:verovec/claude-workspace.git ~/projects/my-project
cd ~/projects/my-project
export GITHUB_TOKEN=...     # add to your shell profile, not the repo
export LINEAR_API_KEY=...   # Linear: Settings > API > Personal API keys
gitnexus setup              # one-time per machine: registers the GitNexus MCP server with Claude Code
# Open the folder in Claude Code and run /setup
```

`/setup` confirms each destructive step and ends with a summary of what was created and what is
left to fill. The full walkthrough, the optional MCP servers and the manual fallback when `gh` is
unavailable are in [`SETUP.md`](SETUP.md).

## How it works

```
  Clone         one clone of the template per project; the clone becomes the project repository
     |
  /setup        detach the remote, ask identity and stack, scaffold stack/, build the GitNexus index
     |
  /roadmap      sync Linear into the state file: card list, dependency graph, computed ready queue
     |
  /pick         claim the top ready card (In Progress plus a CLAIM nonce), open a worktree under .claude/worktrees/
     |
  Deliver       TDD, /code-review, full suite green, PR opened, card set to In Review; the human merges
     |
  /reconcile    rebase the per-card branches onto latest main, resolving conflicts per branch, never pushing
```

The claim is race-safe because Linear stamps every comment with a server timestamp: each session
posts `CLAIM <nonce>`, waits a short jitter, and the earliest comment wins; the loser moves to the
next ready card and never reverts a state. `/pick --steal <ID>` reclaims a card left `In Progress`
by a session that died.

## Commands

| Command | Purpose |
|---------|---------|
| `/setup` | Bootstrap a new project: detach the template remote, scaffold the chosen stack at latest versions, generate stack-tuned config, create and link a new GitHub repo |
| `/roadmap` | Sync the roadmap state file from Linear (card list, dependency graph, computed ready queue) |
| `/pick` | Claim the next ready card (parallel-safe) and deliver it in an isolated worktree |
| `/card` | Create or update a Linear card (rules live in the `roadmap-linear` skill) |
| `/research` | Verify current best practice and latest stable version before integrating a pattern |
| `/version` | Compare the local `VERSION` with the Linear version card |
| `/reconcile` | Rebase per-card worktree branches onto latest `main`, resolving conflicts per branch |
| `/nexus` | Refresh the GitNexus code index (`force` re-indexes from scratch) |
| `/mayday` | Router that points you to the right command |

## Tech stack

| Layer | Tech | Location |
|-------|------|----------|
| Commands, skills, subagents, hooks | Markdown and Bash for Claude Code, the only IDE surface | `.claude/commands`, `.claude/skills`, `.claude/agents`, `.claude/hooks` |
| Code intelligence | GitNexus CLI and MCP server, `nexus-sync.sh` SessionStart hook | `.claude/hooks/nexus-sync.sh`, `.claude/commands/nexus.md` |
| Always-on rules and permissions | `CLAUDE.md`, force-push to `main` denied in settings | repository root, `.claude/settings.json` |
| MCP servers | context7, GitHub, Linear, trusted through `enabledMcpjsonServers` | `.mcp.json`, `.claude/settings.json` |
| CI | GitHub Actions, reusable `workflow_call` blocks, OIDC to AWS | `.github/workflows` |
| Agent-tree templates | Markdown templates generated on demand by `/setup` | `templates/` |
| Dev environment | devcontainer (universal image, Terraform and `gh` features), VS Code settings | `.devcontainer`, `.vscode` |

Details in [Architecture](docs/architecture.md).

## Documentation

| Topic | Where |
|-------|-------|
| Layout, skills, subagents, hooks, GitNexus, MCP servers, CI | [`docs/architecture.md`](docs/architecture.md) |
| Bootstrap steps, parallel card delivery, recipes, conventions | [`docs/development.md`](docs/development.md) |
| Full setup guide, optional MCP servers, manual fallback | [`SETUP.md`](SETUP.md) |
| Everything else | [`docs/`](docs/README.md) |

## Contributing

Issues and pull requests are welcome. The template follows its own rules: never commit, push or
deploy without explicit approval, no emojis (the hook blocks them), no comments that restate the
code, and the latest stable version verified before a new pattern is integrated. The
`slash-commands` skill explains how to author a command.

Author: [Clement Verove](https://github.com/verovec)
