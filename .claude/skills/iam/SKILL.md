---
name: iam
description: Use when designing or reviewing AWS IAM policies, roles, or trust relationships in this workspace - permission-design rules, not Terraform mechanics
---

# IAM Permission Design

IAM lives in `stack/terraform/`. This skill governs what permissions to grant; the `terraform` skill governs how to write the resources and the `ci` skill owns the deploy pipeline. Keep them separate.

## Permission completeness

When granting access to a new AWS service, enumerate the full resource lifecycle, not just the obvious actions:

| Category | Examples |
|---|---|
| Create | CreateBucket, CreateTable, StartQueryExecution |
| Read/Describe | Get*, Describe*, List* |
| Update | Put*, Update* |
| Delete | Delete* |
| Tag/Untag | TagResource, UntagResource |

- Add implicit dependencies: Athena needs `s3:PutObject`/`s3:GetObject` on the results bucket; ALB access logs need `s3:PutObject` on the log bucket; KMS-encrypted resources need the matching `kms:*` actions.
- The Terraform provider refreshes read state on every plan -> missing read/describe actions break plans, not just applies.

## Least privilege

- Scope resource ARNs precisely. Never use blanket `*` unless the API has no resource-level scoping -- and when forced, document why in a comment on the statement.
- Gate sensitive actions with conditions: `iam:PassRole` restricted via `iam:PassedToService`, broad reads narrowed by tag or path conditions.

## CI OIDC trust

- The GitHub OIDC deploy role trust policy MUST pin the subject to `repo:<org>/<repo>:ref:<branch>`. Never `:*` -- that lets any branch or fork assume the role. See the `ci` skill for the matching workflow side.

## Authoring style

- Write policies readably: prefer a policy-document data source, or a clearly structured `jsonencode`.
- One statement per concern, each with a semantic `Sid` -> reviewable, greppable, auditable.

## Red flags / Don't

- No `*:*` or `Action: "*"` on `Resource: "*"`.
- No unpinned (`:*`) OIDC trust subject.
- No missing read/describe or tag actions when granting write access to a service.
