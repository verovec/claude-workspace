# Claude Workspace

A **Claude Code dedicated** monorepo project template. Clone it once, run `/setup`, and you
get a runnable project (frontend + backend + Terraform/AWS) wired with AI-native tooling, CI,
and Linear integration.

This is the Claude-only edition: no `.cursor/`, no `.agent/`, no `AGENTS.md`. If you need
Cursor / Antigravity support too, use the multi-IDE twin at
[`agent-factory`](https://github.com/verovec/agent-factory).

## Philosophy: native-first and lean

Context is expensive, so almost nothing is always-on. `CLAUDE.md` carries only the rules
that apply to every task. Everything else is pulled on demand:

- **Skills** (`.claude/skills/`) — knowledge loaded only when relevant (coding philosophy,
  Linear/roadmap rules, how to research a new pattern).
- **Subagents** (`.claude/agents/`) — noisy work (research, review, scaffolding) runs in an
  isolated context and reports back a summary.
- **Code structure** comes from **GitNexus** (the code-intelligence layer: impact analysis,
  symbol context, execution-flow search) + Context7, not hand-maintained docs. The
  [Understand-Anything](https://github.com/Egonex-AI/Understand-Anything) plugin is an optional
  alternative.
- **Hooks** (`.claude/hooks/`) — invisible non-negotiables (e.g. no emojis) plus a SessionStart
  hook that keeps the GitNexus index fresh in the background.

`.claude/` is the single source of truth. There are no other IDE surfaces to keep in sync.

## Layout

The workspace **is** the project monorepo. Clone it once per project; it becomes that
project's repo. Application code lives in `stack/` (committed).

```
~/projects/my-project/                <-- template clone (becomes the project repo)
  .claude/                            <-- source of truth
    commands/   skills/   agents/   hooks/   settings.json
  .github/workflows/                 <-- reusable + stack-aware CI
  .vscode/  .devcontainer/
  CLAUDE.md  SETUP.md  .mcp.json
  templates/                         <-- optional agent-tree templates (generated on demand)
  stack/                             <-- project code (committed)
    backend/  frontend/  terraform/  docs/
```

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

## Parallel card delivery

Cards are delivered from Linear, one card per session, and several sessions can run at once:

1. **`/roadmap`** syncs Linear into the state file and computes a **ready queue** - the cards
   whose dependencies (`depends_on`) are all `Done`, ordered by priority then critical-path
   impact. This feature tracker tells a session which card to pick next.
2. **`/pick`** (run it in each session) claims the top ready card. Claiming flips the card to
   `In Progress` and posts a `CLAIM <nonce>` comment; the earliest comment (by Linear's server
   timestamp) wins, so two sessions never take the same card. The winner gets an isolated
   worktree under `.claude/worktrees/<branch>` and delivers it (TDD -> `/code-review` -> PR ->
   In Review) without touching the others.
3. **`/reconcile`** rebases the per-card worktree branches onto latest `main` when they drift.
4. **`/pick --steal <ID>`** reclaims a card left `In Progress` by a session that died.

Rules live in the `roadmap-linear` and `delivering-linear-cards` skills.

## Quick start

```bash
git clone git@github.com:verovec/claude-workspace.git ~/projects/my-project
cd ~/projects/my-project
export GITHUB_TOKEN=...   LINEAR_API_KEY=...   # referenced by .mcp.json, never committed
gitnexus setup   # one-time: register the GitNexus MCP server (optional but recommended)
# In Claude Code: run /setup
```

See [`SETUP.md`](SETUP.md) for the full guide.

## MCP servers

`.mcp.json` ships a lean default set, trusted explicitly via
`.claude/settings.json` (`enabledMcpjsonServers`). Secrets are `${ENV}` references, never
literals:

- **context7** — up-to-date library docs on demand
- **github** — repo / PR / issue operations
- **linear** — roadmap and card management

Optional servers (database, browser) are offered by `/setup`, off by default.

## Code intelligence (GitNexus)

[GitNexus](https://github.com/looptech-ai) is the code-intelligence layer: a local CLI plus an
MCP server that indexes the repo into a knowledge graph (symbols, call relationships, execution
flows) and exposes impact analysis, symbol context, and flow search to Claude.

- **One-time:** `gitnexus setup` registers the MCP server with Claude Code (global, not in
  `.mcp.json`). Without it the integration is a no-op — nothing breaks.
- **Always fresh:** a SessionStart hook (`.claude/hooks/nexus-sync.sh`) re-indexes in the
  background each session with `--index-only`, so it never mutates tracked files.
- **On demand:** `/nexus` refreshes the index now; `/nexus force` re-indexes from scratch.
- **Self-documenting:** the first full `gitnexus analyze` writes a managed block into `CLAUDE.md`
  and generates per-task skills under `.claude/skills/gitnexus/`.

## Conventions

- **Never commit, push, or deploy without explicit approval.** This is the first always-on
  rule in `CLAUDE.md`.
- No emojis. Best practice and long-term maintainability first.
- Infrastructure is always Terraform on AWS.

## Version

`VERSION` is the local anchor (currently `5.0.0`); a Linear card titled
`agent-industry-version` mirrors it per workspace.

## Credits

Author: Clement VEROVE <verove.clement@gmail.com>
