# Development

## Prerequisites

- `git`.
- The GitHub CLI, authenticated (`gh auth status`); `/setup` uses it to create and link the repo.
- Node.js with `npx`, to run the stack scaffolding CLIs.
- Claude Code, the only agent interface this template targets.
- `GITHUB_TOKEN` (a personal access token with repo scope) and `LINEAR_API_KEY` (Settings > API >
  Personal API keys) exported in your shell before launching Claude Code. `.mcp.json` references
  them as `${VAR}`; never commit real secrets.
- GitNexus, optional but recommended: `gitnexus setup` once per machine registers its MCP server
  with Claude Code. The CLI lives at `/usr/local/bin/gitnexus`. The Understand-Anything plugin
  (`/plugin` marketplace, commands `/understand` and `/understand-onboard`) is an alternative.

## What `/setup` does

1. Checks preconditions: `git`, `gh` (authenticated) and `node`/`npx`.
2. Detaches the template remote (`git remote remove origin`), after confirmation.
3. Asks for the project identity: name, slug, description, GitHub visibility.
4. Asks about the stack: frontend (Next.js, React with Vite, SvelteKit, none), backend (FastAPI,
   NestJS, Go, none); infrastructure is always Terraform on AWS, so only the region and the remote
   state backend are asked.
5. Presents the optional MCP menu (database, browser or automation).
6. Asks which CI workflows to keep (lint, test, terraform, deploy).
7. Scaffolds a runnable skeleton under `stack/` with the official latest CLIs, plus a
   `.devcontainer` and `docker-compose` for local development. No `terraform apply`.
8. Generates a stack-tuned Claude config: a lean `CLAUDE.md`, per-stack skills under
   `.claude/skills/<tech>/SKILL.md`, the chosen servers in `.mcp.json`, `.factory-state.json`, and
   optionally a lean agent tree (master and roadmap) from `templates/`.
9. Builds the GitNexus index with a first `gitnexus analyze`, so the knowledge graph, the managed
   `CLAUDE.md` block and the `.claude/skills/gitnexus/` skills land in the initial commit; skipped
   with a note when the CLI is absent.
10. Trims CI to the chosen stack, keeping the reusable `_*.yml` blocks still referenced.
11. Creates and links a new GitHub repo with `gh repo create <slug> --<visibility> --source=.
    --remote=origin --push`, committing first if the tree is dirty.
12. Optionally creates or links a Linear project and runs `/roadmap` to seed the state file.
13. Prints a summary: what was created, which MCP servers and CI are enabled, the next steps.

If `gh` is unavailable, create the repository on github.com, then `git remote add origin
https://github.com/<your-org>/<your-repo>.git` and `git push -u origin main`; `/setup` detects the
existing remote and skips `gh repo create`.

## Parallel card delivery

Cards are delivered from Linear, one card per session, and several sessions can run at once.

1. `/roadmap` syncs Linear into the state file and computes a ready queue: the cards whose
   `depends_on` cards are all `Done`, ordered by priority, then by unblock-count (how many cards
   they transitively block), then by card number. The queue is derived; fix `depends_on` or card
   states and re-run `/roadmap` rather than editing it.
2. `/pick`, run in each session, walks the queue top-down and claims the first card it can:
   fetch it live and skip it unless it is `Todo`, generate a nonce (`openssl rand -hex 4`), set
   the card to `In Progress`, post a comment `CLAIM <nonce>`, sleep a jitter of 2 to 5 seconds,
   re-fetch the comments. The earliest `CLAIM` by Linear's server `createdAt` wins (tie-break:
   smallest nonce). A loser leaves the card alone and moves on; it never reverts a state.
3. The winner gets a worktree under `.claude/worktrees/<branch>` (native `EnterWorktree`, or
   `git worktree add .claude/worktrees/<branch> -b <branch> main`) and delivers the card there:
   tests first, implementation, `/code-review` applied, full suite green, boxes checked on the
   card, PR opened, card set to `In Review` with the PR linked. The human merges and the card
   goes to `Done` only after the merge.
4. `/reconcile` rebases the per-card branches onto latest `main` when they drift, resolving
   conflicts semantically from the card's intent and running the build and tests per branch. It
   never pushes and never combines branches.
5. `/pick --steal <ID>` reclaims a card left `In Progress` by a session that died.

Branch names are `<TEAM>-<NUMBER>-<slug>`: the card identifier as Linear shows it, a dash, then 3
to 5 lowercase words joined by underscores. No author prefix, no dashes inside the slug.

## Recipes

```sh
gh auth status                                              # the GitHub CLI must be authenticated before /setup
export GITHUB_TOKEN=... LINEAR_API_KEY=...                  # read by .mcp.json through ${VAR}, never committed
gitnexus setup                                              # one-time per machine: register the GitNexus MCP server
gitnexus status                                             # indexed commit versus current commit
gitnexus analyze --index-only                               # what the SessionStart hook and /nexus run (add --force to rebuild)
jq . .mcp.json .claude/settings.json                        # both JSON files must stay valid after an edit
git worktree list                                           # one worktree per card branch under .claude/worktrees/
cat VERSION                                                 # local version anchor, mirrored by the Linear version card
```

There is no build and no test suite in the template itself: validation is file existence, JSON
validity and a grep for stray references. Project tests live under `stack/` once scaffolded.

## Adding a command

1. Author the body in `.claude/commands/<name>.md`: a single `description:` frontmatter line, an
   imperative body in `## Step N` headings, optional `## Arguments` and `## Verify` sections,
   `$ARGUMENTS` when input is needed.
2. Delegate durable rules to a skill and dispatch heavy work to a subagent; the command only
   orchestrates.
3. List the command in `/mayday`, the router, and in the `Commands` section of `CLAUDE.md`.

## Conventions

- Never commit, push or deploy without explicit approval. Opening the PR for a card is part of the
  delivery hand-off and does not need separate approval; merging stays the human's call.
- No emojis anywhere; the `PreToolUse` hook enforces it on writes.
- No comments that restate the code. Small focused files, DRY, YAGNI, delete dead code.
- Verify the latest stable version and the idiomatic integration through Context7, then the web,
  before adding a library or pattern. Record the decision in the per-stack skill.
- Infrastructure is always Terraform on AWS: S3 state with native locking, OIDC in CI, pinned
  provider versions, least-privilege IAM enumerated per resource lifecycle.
- Linear card content never mentions agent files, paths or the workspace structure.
