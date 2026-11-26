# 邮件通知

[English](email-notifications.md) | [中文](email-notifications_zh-CN.md)

面向 `@maitask/email-sender` 的包级示例。

## 适用范围

- Runtime 包执行 API
- 基于邮件服务商的外发链路
- 不依赖工作流调度器

## 前置条件

```bash
RUNTIME_URL="http://127.0.0.1:18182"
EMAIL_PKG='@maitask/email-sender'
EMAIL_PKG_URL='@maitask%2Femail-sender'
export SENDGRID_API_KEY="<your-sendgrid-api-key>"
```

若启用了 `SERVICE_AUTH_ENABLED=true`，直接调用 Runtime HTTP API 需携带四个服务签名头（`X-Service-ID`、`X-Timestamp`、`X-Request-Nonce`、`X-Signature`），或在受鉴权部署中通过 Plane（`http://127.0.0.1:18181`）发起执行。

在 Runtime 检查包是否可用（官方包由工作区或存储同步，无需通过 HTTP 安装）：

```bash
curl -sS "${RUNTIME_URL}/packages/${EMAIL_PKG_URL}" | jq
```

## 步骤

1. 生成请求体（将 `provider` 放在 `input`，服务端策略放在 `options`，密钥通过 `options.secrets` 或 `context.secrets` 传入）。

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

2. 执行包。

```bash
curl -sS -X POST "${RUNTIME_URL}/packages/${EMAIL_PKG_URL}/execute" \
  -H 'Content-Type: application/json' \
  -d @/tmp/email_request.json \
  > /tmp/email_response.json
```

## 验证

```bash
jq -e '.success == true and .data.output.success == true' /tmp/email_response.json
jq '.data.output.data.items[0].data' /tmp/email_response.json
```

## 边界说明

- 投递成功受服务商凭据、发信域策略与额度影响。
- 生产环境建议将该包纳入 Plane 的 workflow/schedule 策略统一治理。
