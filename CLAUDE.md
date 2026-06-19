# Claude-First Workspace

This repo is a project template. The workspace IS the monorepo: project code lives in
`stack/` (backend/, frontend/, terraform/, docs/). Run `/setup` to bootstrap a new project.

## Always-on rules
- Never commit, push, or deploy on your own. Always ask for explicit approval first.
- Best practice and long-term maintainability first.
- Before integrating a new library/pattern/tool, verify current best practice and latest
  stable version via Context7 (web search if needed) before writing code.
- Never use emojis. No comments that restate code. Only touch files needed for the task.
- Code structure comes from GitNexus (the code-intelligence layer) and Context7 on demand. Do
  not hand-maintain large structure documents. Run `gitnexus_impact` before editing a symbol
  and `gitnexus_detect_changes` before committing; never rename with find-and-replace
  (use `gitnexus_rename`).

## GitNexus (code intelligence)
The primary way to understand and safely change code. A SessionStart hook
(`.claude/hooks/nexus-sync.sh`) keeps the index fresh in the background; `/nexus` refreshes it
on demand. The first `gitnexus analyze` writes a managed block into this file and generates
per-task skills under `.claude/skills/gitnexus/`; the hook only re-indexes (`--index-only`) and
never mutates tracked files. If `gitnexus` is not installed, the hook is a no-op and these
tools are simply unavailable. See `/setup` for the one-time `gitnexus setup`.

## On-demand context (load only when relevant)
- Writing/reviewing code -> coding-philosophy skill.
- Linear cards / roadmap -> roadmap-linear skill; commands `/roadmap`, `/card`.
- Implementing a card / parallel card delivery -> delivering-linear-cards skill; commands `/pick`, `/reconcile`.
- Integrating a new pattern -> research-patterns skill; command `/research`.
- Understanding code / impact / refactoring -> GitNexus tools; command `/nexus` (re-index). The
  Understand-Anything plugin (`/understand`, `/understand-onboard`) is an optional alternative.

## Commands
`/setup` (bootstrap), `/roadmap`, `/pick`, `/card`, `/research`, `/version`, `/reconcile`, `/nexus` (re-index), `/mayday` (router).

## State
`.factory-state.json` (gitignored) holds identity, Linear ids, and the `stack` choices.
