---
name: terraform
description: Use when writing, reviewing, or planning infrastructure for this workspace - it is always Terraform on AWS
---

# Terraform on AWS

Infrastructure is ALWAYS Terraform on AWS. No ClickOps, no other IaC tool. Follow `coding-philosophy`:
best practice and long-term maintainability first, lean, no dead code.

## Layout
- All infra code lives in `stack/terraform/`.
- Directory-per-environment (`dev/`, `prod/`) plus a shared `modules/` directory for reuse.
- Pin the `terraform` required_version and every provider version (`required_providers`).
- Before adding or bumping a provider or module, verify the current stable version via Context7
  (see `research-patterns`). Do not pin from memory.

## State
- Remote backend in S3 with native S3 locking: set `use_lockfile = true`. No DynamoDB lock table.
- Enable versioning on the state bucket; one state key per environment.

## Auth
- CI assumes an AWS role via GitHub OIDC (`id-token: write`). No long-lived access keys anywhere.
- `terraform plan` runs on every PR; `apply` runs only on `main`. See `ci` for the pipeline.
- Reference implementation: `.github/workflows/terraform.yml` -> `_terraform.yml`.

## Conventions
- Least-privilege IAM, enumerating the full action set per resource -> see `iam`.
- Tag every resource consistently (env, owner, project) via provider `default_tags`.
- Prefer modules over copy-paste; keep envs thin and composition in `modules/`.
- Wire app infra to the relevant skills: `lambda` for functions, `monitoring` for alarms/dashboards.

## Red flags / Don't
- No hardcoded secrets, account IDs, or ARNs -> variables, data sources, or the secret store.
- Don't `apply` to prod from a laptop; prod changes go through CI on `main`.
- Don't merge without reading the `plan` output; an unreviewed plan is an unreviewed change.
