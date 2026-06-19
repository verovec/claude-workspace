# Claude-First Project Template

A Claude-first monorepo project template. Clone it once, open in Claude Code, and run `/setup` to bootstrap a production-ready project with AI-native tooling, CI, and Linear integration.

---

## Prerequisites

- **git** — version control
- **GitHub CLI** (`gh`) — authenticated (`gh auth status`); used to create and link the project repo
- **Node.js + npx** — required to run the stack scaffolding CLIs
- **Claude Code** — the agent interface this template is designed for
- **API keys** — export these as environment variables before launching Claude Code. The committed `.mcp.json` references them via `${VAR}`, so no secret is ever written to a tracked file:
  - `GITHUB_TOKEN` — a GitHub personal access token with repo scope
  - `LINEAR_API_KEY` — a Linear API key (Settings > API > Personal API keys)

```bash
export GITHUB_TOKEN=...   # add to your shell profile, not the repo
export LINEAR_API_KEY=...
```

Never commit real secrets. `.mcp.json` is committed but contains only `${VAR}` references. For supply-chain hardening you may pin exact MCP package versions in `.mcp.json` and add a gitleaks pre-commit hook.

---

## Recommended: GitNexus (code intelligence)

GitNexus is the code-intelligence layer this template is wired for. It indexes the repo into a
knowledge graph and exposes impact analysis, symbol context, and execution-flow search to Claude,
so structure comes from the graph instead of hand-maintained docs or slow file reads.

```bash
gitnexus setup    # one-time: registers the GitNexus MCP server with Claude Code
```

This is global (not stored in `.mcp.json`) and only needs to run once per machine. After `/setup`
scaffolds the stack, a first `gitnexus analyze` builds the index, writes a managed block into
`CLAUDE.md`, and generates per-task skills under `.claude/skills/gitnexus/`. From then on a
SessionStart hook (`.claude/hooks/nexus-sync.sh`) keeps the index fresh in the background, and
`/nexus` refreshes it on demand. If `gitnexus` is not installed, the hook is a no-op and the
integration is simply unavailable — nothing breaks.

Prefer a plugin instead? The **Understand-Anything** plugin (installed via the Claude Code
`/plugin` marketplace) is an optional alternative that provides a similar code knowledge graph.

---

## Quick Start

```bash
git clone https://github.com/verovec/agent-factory.git my-project
cd my-project
```

1. Open the `my-project` folder in Claude Code.
2. Run `gitnexus setup` once to register the GitNexus MCP server (optional but recommended).
3. Export `GITHUB_TOKEN` and `LINEAR_API_KEY` in your shell.
4. Run `/setup`.

---

## What `/setup` Does

1. **Checks preconditions** — verifies `git`, `gh` (authenticated), and `node`/`npx` are available.
2. **Detaches the template remote** — removes the `origin` remote so the new project is not linked back to this template.
3. **Asks for project identity** — project name, slug, and description; written into the agent config.
4. **Asks about the stack** — frontend framework (e.g. Next.js, none), backend framework (e.g. FastAPI, none); infrastructure is always Terraform on AWS.
5. **Presents the optional MCP menu** — lets you enable additional MCP servers (database, browser/automation) for this project.
6. **Asks which CI to keep** — removes the workflows you do not need.
7. **Scaffolds a runnable skeleton** under `stack/` using the official latest CLIs for each chosen technology (no `terraform apply`).
8. **Generates a stack-tuned Claude config** — writes agent files and `.claude/settings.json` entries matched to your stack.
9. **Builds the GitNexus index** — if `gitnexus` is installed, runs a first `gitnexus analyze` so the knowledge graph, the managed `CLAUDE.md` block, and the `.claude/skills/gitnexus/` skills exist from day one (skipped with a note if the CLI is absent).
10. **Trims CI** — deletes the workflow files that do not match your chosen CI provider.
11. **Creates and links a new GitHub repo** — runs `gh repo create` with your project name and pushes the initial commit.
12. **Optionally creates a Linear project** — if a `LINEAR_API_KEY` is present, scaffolds a Linear project and writes its ID into `.factory-state.json`.
13. **Prints a summary** — lists what was created, what secrets still need filling, and the next steps.

---

## Default MCP Servers

Configured in `.mcp.json` and enabled via `.claude/settings.json` (`enabledMcpjsonServers`):

| Server | Transport | Package | Purpose |
|--------|-----------|---------|---------|
| **context7** | stdio | `@upstash/context7-mcp` | Up-to-date library documentation on demand — fetches current API docs so Claude never relies on stale training data |
| **github** | http | GitHub MCP (remote) | Repository operations, pull requests, issues, and code search directly in the agent |
| **linear** | stdio | `@mkusaka/mcp-server-linear` | Linear card management — create, read, and update issues, projects, and roadmap state |

`.mcp.json` references `${GITHUB_TOKEN}` and `${LINEAR_API_KEY}`; export those env vars before launching Claude Code and the servers pick them up automatically.

---

## Optional MCP Servers

Available via the MCP menu during `/setup`:

- **Database** — `@bytebase/dbhub`; gives Claude read/write access to your database for schema inspection and query assistance.
- **Browser / automation** — enables Claude to open, navigate, and interact with a browser for E2E testing assistance and UI verification.

These are not enabled by default. Select them during `/setup` if your stack needs them.

---

## Manual Fallback

If `gh` is unavailable or you prefer to create the GitHub repo by hand:

1. Create the repo in the GitHub web UI (github.com/new).
2. Back in the project directory, add the remote and push:

```bash
git remote add origin https://github.com/<your-org>/<your-repo>.git
git push -u origin main
```

Then continue running `/setup` — it will detect that a remote is already configured and skip the `gh repo create` step.

---

## Commands

| Command | Purpose |
|---------|---------|
| `/setup` | Bootstrap the project (run once after cloning) |
| `/roadmap` | View and update the Linear roadmap |
| `/card` | Create or update a Linear card |
| `/research` | Verify current best practice and latest version before integrating a pattern |
| `/version` | Compare the local `VERSION` file with the Linear version card |
| `/nexus` | Refresh the GitNexus code index (`force` re-indexes from scratch) |
| `/mayday` | Menu/router that points you to the right command |

Commands live in `.claude/commands/`.
