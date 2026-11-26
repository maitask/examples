# Monitoring and Alerts

[English](monitoring-alerts.md) | [中文](monitoring-alerts_zh-CN.md)

Monitoring pipeline with threshold validation and optional notifications.

## Scope

- Runtime package execution
- Threshold checks via `@maitask/data-validator`
- Optional Slack/email notifications
- File artifact for audit trail

## Prerequisites

```bash
RUNTIME_URL="http://127.0.0.1:18182"
OUTPUT_ROOT="${MAITASK_OUTPUT_ADAPTER_ROOT:-${TMPDIR:-/tmp}/maitask-output}"
VALIDATOR_PKG='@maitask/data-validator'
VALIDATOR_PKG_URL='@maitask%2Fdata-validator'
SLACK_PKG_URL='@maitask%2Fslack-notifier'
EMAIL_PKG_URL='@maitask%2Femail-sender'
```

When `SERVICE_AUTH_ENABLED=true`, include the four service HMAC headers (`X-Service-ID`, `X-Timestamp`, `X-Request-Nonce`, `X-Signature`) on direct Runtime HTTP calls, or execute packages through Plane (`http://127.0.0.1:18181`).

Optional credentials:

```bash
export SLACK_WEBHOOK_URL="https://hooks.slack.com/services/..."
export SENDGRID_API_KEY="<your-sendgrid-api-key>"
```

Check required packages on Runtime:

```bash
for pkg in '%40maitask%2Fdata-validator' '%40maitask%2Fslack-notifier' '%40maitask%2Femail-sender'; do
  curl -sS "${RUNTIME_URL}/packages/${pkg}" | jq
done
```

## Steps

1. Generate metrics snapshot.

```bash
cat > /tmp/system_metrics.json <<'JSON'
{"host":"prod-api-01","cpu_usage":86,"memory_usage":74,"response_time_ms":240}
JSON
```

2. Validate threshold breaches.

```bash
curl -sS -X POST "${RUNTIME_URL}/packages/${VALIDATOR_PKG_URL}/execute" \
  -H 'Content-Type: application/json' \
  -d "{\"input\":[$(cat /tmp/system_metrics.json)],\"options\":{\"validation_mode\":\"report-only\",\"custom_rules\":[{\"field\":\"cpu_usage\",\"rule\":\"numeric\"},{\"field\":\"memory_usage\",\"rule\":\"numeric\"},{\"field\":\"response_time_ms\",\"rule\":\"numeric\"}]}}" \
  > /tmp/monitor_validation.json
```

3. Build normalized alert payload.

```bash
jq -n \
  --arg ts "$(date -u +%Y-%m-%dT%H:%M:%SZ)" \
  --argjson metrics "$(cat /tmp/system_metrics.json)" \
  --argjson validation "$(cat /tmp/monitor_validation.json)" \
  '{timestamp:$ts,metrics:$metrics,validation:$validation,severity:(if $metrics.cpu_usage>=80 or $metrics.response_time_ms>=200 then "warning" else "ok" end)}' \
  > /tmp/monitor_alert_payload.json
```

4. Persist alert payload under Runtime's configured file adapter root (`reports/monitor-alert-payload.json`).

```bash
curl -sS -X POST "${RUNTIME_URL}/output" \
  -H 'Content-Type: application/json' \
  -d "{\"adapter\":\"file\",\"data\":$(cat /tmp/monitor_alert_payload.json),\"config\":{\"path\":\"reports/monitor-alert-payload.json\",\"format\":\"json\"}}" \
  > /tmp/monitor_output_response.json
jq . /tmp/monitor_output_response.json
```

5. Optional: send Slack notification.

```bash
if [ -n "$SLACK_WEBHOOK_URL" ]; then
  curl -sS -X POST "${RUNTIME_URL}/packages/${SLACK_PKG_URL}/execute" \
    -H 'Content-Type: application/json' \
    -d "{\"input\":{\"text\":\"[Maitask] monitor warning: prod-api-01 cpu=86 rt=240ms\"},\"options\":{\"webhookUrl\":\"${SLACK_WEBHOOK_URL}\"}}" \
    > /tmp/monitor_slack_response.json
fi
```

6. Optional: send email notification.

```bash
if [ -n "$SENDGRID_API_KEY" ]; then
  jq -n --arg key "$SENDGRID_API_KEY" '{
    input: {
      provider: "sendgrid",
      from: { email: "alerts@example.com", name: "Maitask Monitor" },
      to: [{ email: "oncall@example.com", name: "Oncall" }],
      subject: "[Maitask] Monitor warning",
      content: {
        text: "prod-api-01 exceeded threshold: cpu=86, response_time_ms=240"
      }
    },
    options: {
      apiKeySecret: "SENDGRID_API_KEY",
      secrets: {
        SENDGRID_API_KEY: $key
      }
    }
  }' > /tmp/monitor_email_request.json

  curl -sS -X POST "${RUNTIME_URL}/packages/${EMAIL_PKG_URL}/execute" \
    -H 'Content-Type: application/json' \
    -d @/tmp/monitor_email_request.json \
    > /tmp/monitor_email_response.json
fi
```

## Verification

```bash
jq -e '.success == true and .data.output.success == true' /tmp/monitor_validation.json
jq -e '.success == true and .data.status == "sent"' /tmp/monitor_output_response.json
jq -e '.validation.success == true and .validation.data.output.success == true and .severity == "warning"' "${OUTPUT_ROOT}/reports/monitor-alert-payload.json"
```

## Limits

- This example is threshold-based and intentionally simple.
- Plane workflows/schedules should own production alert policies and escalation paths.
