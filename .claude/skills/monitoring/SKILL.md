---
name: monitoring
description: Use when adding or reviewing observability - alarms, dashboards, metrics, structured logs, health checks on AWS
---

# Monitoring on AWS

Observability is CloudWatch on AWS, defined as code. No click-ops. Follow `coding-philosophy`:
lean, best practice first, no dead code.

## Alarms and dashboards as code
- All alarms, dashboards, and SNS wiring live in `stack/terraform/` -> see `terraform`.
- Verify provider idioms via Context7 before adding a new alarm or metric type. Do not pin from memory.

## Alerting flow
- metric -> CloudWatch alarm -> SNS topic -> notifier (small Slack-forwarder Lambda, see `lambda`) -> channel.
- Set BOTH `alarm_actions` and `ok_actions` so the channel sees recovery, not just firing.

## treat_missing_data doctrine
- Choose deliberately per alarm and document why:
  - `breaching` for signals that MUST always report (e.g. running task count) -> silence is failure.
  - `notBreaching` / `missing` for sparse metrics -> absence is normal.

## Logs and health
- The app emits structured JSON logs only. No `print` / `console.log`.
- Expose `/healthz` (or equivalent); load-balancer / orchestrator health checks read it and drive availability alarms.

## Naming and reuse
- Consistent metric / alarm / namespace names across the stack.
- Prefer metric-math and `SEARCH` expressions so new resources auto-appear on dashboards -> no manual fan-out.

## Region gotcha
- CloudFront and WAF metrics live in `us-east-1`. Their alarms and any forwarder MUST be in `us-east-1` too.

## Red flags / Don't
- Don't hand-create alarms or dashboards in the console -> Terraform only.
- Don't leave `treat_missing_data` at its default -> decide and document it.
- Don't omit `ok_actions` -> alarms that never clear become noise.
