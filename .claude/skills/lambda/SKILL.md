---
name: lambda
description: Use when adding or changing an AWS Lambda function - provisioning, packaging, IAM, triggers, and observability conventions
---

# AWS Lambda Conventions

Provision every Lambda through Terraform in `stack/terraform/` -- one module per function or
function-group. Never click-create in the console. See the `terraform` skill for module layout.

## Packaging

- Pick one per function: a prebuilt zip artifact via an `archive_file` data source with
  `source_code_hash`, OR a container image. Keep dependencies out of the repo.
- Handler source lives under `stack/` and is built into the artifact -- never vendor deps in git.
- Choose the runtime deliberately: `provided.al2023` for Go, `pythonX.Y` for Python, etc.
  Verify the latest supported runtime via Context7 (see the `research-patterns` skill).

## Logs and IAM

- Each function OWNS its `aws_cloudwatch_log_group` with a finite `retention_in_days`.
  `depends_on` the role-policy attachment and the log group.
- Attach a least-privilege execution role (see the `iam` skill) -- scope every action and ARN.
  No `*` actions, no `*` resources.

## Invocation and Config

- Wire each trigger explicitly: EventBridge schedule/Scheduler, SNS, API Gateway, etc.,
  with an `aws_lambda_permission` granting the calling principal.
- Pass config via environment variables. Oversized or shared config -> SSM Parameter Store,
  not env.

## Observability

- Emit structured logs and metrics the `monitoring` skill can alarm on (errors, throttles,
  duration). Define those alarms alongside the function module.

## Red flags / Don't

- Vendored dependencies committed to git.
- A log group with no `retention_in_days`, or no owned log group at all.
- `*` in an IAM action or resource.
- A trigger with no matching `aws_lambda_permission`.
