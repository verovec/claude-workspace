---
name: ci
description: Use when adding, editing, or reviewing GitHub Actions workflows in this workspace
---

# CI Workflows

GitHub Actions under `.github/workflows/`. Thin trigger workflows call reusable
`workflow_call` building blocks parameterized by `path` and `lang`. Keep new CI in this shape.

## Architecture
- Triggers (`pr.yml`, `terraform.yml`) wire events to jobs; they hold no step logic.
- Reusable blocks (`_lint.yml`, `_test.yml`, `_terraform.yml`) own the steps, reused per stack part.
- A trigger job -> a reusable block via `uses: ./.github/workflows/_x.yml` with `with: { path, lang }`.

## Stack-gating
- Gate jobs with `hashFiles('stack/.../marker') != ''` (or `paths:` filters) so jobs for an
  absent stack part skip. `/setup` trims CI to the chosen stack -- see slash-commands.
- Example: `if: ${{ hashFiles('stack/backend/pyproject.toml') != '' }}`.

## AWS auth
- OIDC only. Job sets `permissions: { id-token: write }`, runs `aws-actions/configure-aws-credentials`,
  assumes the `AWS_ROLE_ARN` secret. No long-lived access keys, ever.

## Terraform CI
- fmt-check + validate always; `plan` on PRs; `apply` ONLY on main.
- Apply-on-main gating lives in the trigger: `apply: ${{ github.ref == 'refs/heads/main' }}`.
- See the terraform skill for module layout and the IAM completeness rules.

## Conventions
| Rule | Why |
|---|---|
| Pin third-party actions to a commit SHA | Tags are mutable; SHAs are not |
| Least-privilege top-level `permissions:`, widen per job | Default-deny token scope |
| Pass `github.event.*` via `env:`, never into `run:` | Untrusted input -> script injection |

## Red flags / Don't
- Unpinned third-party actions (`@v4` for outside actions in security-sensitive jobs).
- Long-lived AWS keys in secrets.
- `apply` reachable from a PR branch.
- Step logic in a trigger workflow instead of a reusable block.
