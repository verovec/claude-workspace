# Architecture

claude-workspace is a project template, not an application: Markdown commands, skills and agents,
JSON settings, Bash hooks and GitHub Actions workflows. There is no runtime of its own; `/setup`
shells out to the official stack CLIs when a project is bootstrapped. It was produced by copying
the finished [`agent-factory`](https://github.com/verovec/agent-factory) template and stripping
the non-Claude surfaces, then grew GitNexus and parallel card delivery.

## Layout

```
.claude/                          the only IDE surface, source of truth
  commands/                       /setup /roadmap /pick /card /research /version /reconcile /nexus /mayday
  skills/                         ci, coding-philosophy, delivering-linear-cards, iam, lambda, monitoring,
                                  research-patterns, roadmap-linear, slash-commands, terraform
  agents/                         researcher, reviewer, scaffolder: scoped tools, own context, sonnet model
  hooks/guards.sh                 PreToolUse on Write|Edit: rejects content that contains an emoji
  hooks/nexus-sync.sh             SessionStart: gitnexus analyze --index-only, detached, flock-guarded
  settings.json                   enabledMcpjsonServers, permissions, hook wiring, enabledPlugins
  worktrees/                      one worktree per card branch, created by /pick (gitignored)
.github/workflows/                pr.yml and terraform.yml triggers; _lint, _test, _terraform reusable blocks
.devcontainer/  .vscode/          universal devcontainer with the Terraform and gh features; editor settings
CLAUDE.md                         always-on rules, GitNexus notes, on-demand pointers, commands, state
SETUP.md                          full bootstrap guide
.mcp.json                         context7, github and linear servers, secrets as ${ENV} references
VERSION                           local version anchor (5.0.0)
templates/                        agent-tree templates: application, platform, sub-master, domain, shared, config
stack/                            project code once /setup has run: backend/ frontend/ terraform/ docs/
```

The workspace is the project monorepo. It is cloned once per project and the clone becomes that
project's repository; application code lives in `stack/` and is committed.

## Always-on versus on-demand

`CLAUDE.md` holds the rules that apply to every task: never commit, push or deploy without
explicit approval; best practice and long-term maintainability first; verify the latest stable
version through Context7 before integrating a library or pattern; no emojis, no comments that
restate the code, only touch the files needed; code structure through GitNexus and Context7, with
`gitnexus_impact` before editing a symbol, `gitnexus_detect_changes` before committing and
`gitnexus_rename` instead of find-and-replace.

Everything else loads only when relevant.

| Skill | Loaded when |
|-------|-------------|
| `coding-philosophy` | Writing or reviewing code: lean, long-term, DRY, YAGNI, no dead code |
| `roadmap-linear` | Creating, updating or syncing Linear cards: MCP tools, card structure, `depends_on`, the ready queue, the version card |
| `delivering-linear-cards` | Implementing a card: executor-ready cards, the claim protocol, branch naming, worktrees, TDD, `/code-review`, PR, status transitions |
| `research-patterns` | Before integrating a library, framework or pattern: Context7 first, then the web, record the decision |
| `ci` | Adding or editing GitHub Actions workflows: trigger plus reusable block convention, stack gating, OIDC |
| `terraform` | Writing infrastructure, always Terraform on AWS: layout, S3 state with `use_lockfile`, OIDC, pinned versions |
| `iam` | Designing IAM policies: permission completeness per lifecycle, least privilege |
| `lambda` | Adding a Lambda: packaging, owned log group, least-privilege role, triggers, observability |
| `monitoring` | Observability as code: alarms, dashboards, `treat_missing_data`, structured logs, health checks |
| `slash-commands` | Authoring a command: orchestrate, delegate rules to skills, dispatch heavy work to subagents |

| Subagent | Role | Tools |
|----------|------|-------|
| `researcher` | Latest stable version and idiomatic integration of one library or pattern | WebSearch, WebFetch, Context7 |
| `reviewer` | Prioritised findings (blocking, should-fix, nit) on a focused diff, never edits | Read, Bash, Grep, Glob |
| `scaffolder` | Runs the official stack-init CLIs under `stack/` during `/setup`, never `terraform apply` | Bash, Read, Write, Edit |

Each subagent runs in an isolated context and returns a summary; the main context stays clean.

## Hooks and permissions

`.claude/settings.json` registers two hooks:

- `guards.sh` on `PreToolUse` for `Write` and `Edit`: reads the tool payload on stdin, extracts
  `content` or `new_string` with `jq` and exits 2 when the text contains an emoji, which blocks
  the write.
- `nexus-sync.sh` on `SessionStart`: if `gitnexus` is on the PATH, runs
  `gitnexus analyze --index-only` detached in the background, under a `flock` keyed on the repo
  path so concurrent sessions never overlap. `--index-only` means it never mutates tracked files.
  Without the CLI the hook is a no-op.

The same file allows `command -v gitnexus` and `gitnexus status` without a prompt and denies
every form of force-push to `main` or `master`, plus `git push * HEAD:main`. The
Understand-Anything plugin is enabled as an optional alternative to GitNexus.

## Code intelligence (GitNexus)

GitNexus is a local CLI plus an MCP server that indexes the repository into a knowledge graph
(symbols, call relationships, execution flows) and exposes impact analysis, symbol context and
flow search to Claude.

- One-time: `gitnexus setup` registers the MCP server with Claude Code (global, not in
  `.mcp.json`). Without it the integration is a no-op; nothing breaks.
- Always fresh: the `SessionStart` hook re-indexes in the background each session.
- On demand: `/nexus` refreshes the index now; `/nexus force` re-indexes from scratch.
- Self-documenting: the first full `gitnexus analyze` (run by `/setup`) writes a managed block
  into `CLAUDE.md` and generates per-task skills under `.claude/skills/gitnexus/`.

## MCP servers

`.mcp.json` ships a lean default set, trusted explicitly through `enabledMcpjsonServers` in
`.claude/settings.json`. Secrets are `${ENV}` references, never literals.

| Server | Transport | Package | Purpose |
|--------|-----------|---------|---------|
| `context7` | stdio | `@upstash/context7-mcp` | Up-to-date library documentation on demand, so Claude never relies on stale training data |
| `github` | http | GitHub MCP (remote, `https://api.githubcopilot.com/mcp/`) | Repository, pull request, issue and code search operations |
| `linear` | stdio | `@mkusaka/mcp-server-linear` | Linear cards, projects and roadmap state |

Optional servers are offered by `/setup` and are off by default: a database server
(`@bytebase/dbhub`, schema inspection and query assistance) and a browser or automation server
(E2E testing assistance and UI verification). For supply-chain hardening, exact MCP package
versions may be pinned in `.mcp.json` and a gitleaks pre-commit hook added.

## Continuous integration

Two layers under `.github/workflows/`:

- Trigger workflows (`pr.yml`, `terraform.yml`) own the `on:` events and only call blocks.
- Reusable blocks (`_lint.yml`, `_test.yml`, `_terraform.yml`) run on `workflow_call`,
  parameterised by `path` and `lang` (`node` or `python`). The `_` prefix marks them callable only.

Jobs are gated on the chosen stack, for example
`if: ${{ hashFiles('stack/backend/pyproject.toml') != '' }}`, so the committed workflows are a
superset and jobs for an absent stack skip. `/setup` trims them further. The Terraform block
always runs `init` and `plan`, applies only when the trigger passes
`apply: ${{ github.ref == 'refs/heads/main' }}`, and authenticates through GitHub OIDC with
`aws-actions/configure-aws-credentials` and an `AWS_ROLE_ARN` secret: no long-lived keys.

## State and version

`.factory-state.json` (gitignored, example in `templates/config/factory-state.json.example`)
holds the project identity, the Linear team and project ids, the agent root and the `stack`
choices. `/roadmap` writes the roadmap state file at
`agent/<org_slug>/plans/ROADMAP-<ORG_UPPER>.md` (the `agent/` directory is gitignored).
`VERSION` is the local anchor, currently `5.0.0`; a Linear card titled `agent-industry-version`
mirrors it per workspace and `/version` compares the two.
