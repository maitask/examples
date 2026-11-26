# Email Notifications

[English](email-notifications.md) | [中文](email-notifications_zh-CN.md)

Package-level example for `@maitask/email-sender`.

## Scope

- Runtime package execution API
- Provider-backed outbound email delivery
- No workflow scheduler dependencies

## Prerequisites

```bash
RUNTIME_URL="http://127.0.0.1:18182"
EMAIL_PKG='@maitask/email-sender'
EMAIL_PKG_URL='@maitask%2Femail-sender'
export SENDGRID_API_KEY="<your-sendgrid-api-key>"
```

When `SERVICE_AUTH_ENABLED=true`, include the four service HMAC headers (`X-Service-ID`, `X-Timestamp`, `X-Request-Nonce`, `X-Signature`) on direct Runtime HTTP calls, or execute packages through Plane (`http://127.0.0.1:18181`).

Check package availability on Runtime (`packages` are synced from workspace/storage rather than installed via HTTP):

```bash
curl -sS "${RUNTIME_URL}/packages/${EMAIL_PKG_URL}" | jq
```

## Steps

1. Create request payload (put `provider` in `input`, provider/network settings in `options`, and credentials via `options.secrets` or `context.secrets`).

```bash
jq -n --arg key "$SENDGRID_API_KEY" '{
  input: {
    provider: "sendgrid",
    from: { email: "noreply@example.com", name: "Maitask Example" },
    to: [{ email: "receiver@example.com", name: "Receiver" }],
    subject: "Maitask Email Notification Test",
    content: {
      text: "This is a test notification from Maitask examples."
    }
  },
  options: {
    apiKeySecret: "SENDGRID_API_KEY",
    secrets: {
      SENDGRID_API_KEY: $key
    }
  }
}' > /tmp/email_request.json
```

2. Execute package.

```bash
curl -sS -X POST "${RUNTIME_URL}/packages/${EMAIL_PKG_URL}/execute" \
  -H 'Content-Type: application/json' \
  -d @/tmp/email_request.json \
  > /tmp/email_response.json
```

## Verification

```bash
jq -e '.success == true and .data.output.success == true' /tmp/email_response.json
jq '.data.output.data.items[0].data' /tmp/email_response.json
```

## Limits

- Delivery success depends on provider credentials, sender domain policy, and quota.
- For production messaging policy, combine this package with Plane workflow/schedule controls.
