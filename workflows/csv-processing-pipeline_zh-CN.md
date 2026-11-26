# CSV 处理流水线

[English](csv-processing-pipeline.md) | [中文](csv-processing-pipeline_zh-CN.md)

使用 parser + validator + 文件输出的 CSV 流水线示例。

## 适用范围

- Runtime HTTP API（`:18182`）
- 包：`@maitask/csv-parser`、`@maitask/data-validator`
- 输出适配器：`file`

## 前置条件

```bash
RUNTIME_URL="http://127.0.0.1:18182"
OUTPUT_ROOT="${MAITASK_OUTPUT_ADAPTER_ROOT:-${TMPDIR:-/tmp}/maitask-output}"
CSV_PKG='@maitask/csv-parser'
CSV_PKG_URL='@maitask%2Fcsv-parser'
VALIDATOR_PKG='@maitask/data-validator'
VALIDATOR_PKG_URL='@maitask%2Fdata-validator'
```

若启用了 `SERVICE_AUTH_ENABLED=true`，直接调用 Runtime HTTP API 需携带四个服务签名头（`X-Service-ID`、`X-Timestamp`、`X-Request-Nonce`、`X-Signature`），或在受鉴权部署中通过 Plane（`http://127.0.0.1:18181`）发起执行。

检查包：

```bash
curl -sS "${RUNTIME_URL}/packages/${CSV_PKG_URL}" | jq
curl -sS "${RUNTIME_URL}/packages/${VALIDATOR_PKG_URL}" | jq
```

## 步骤

1. 解析 CSV。

```bash
cat > /tmp/sales.csv <<'CSV'
name,email,amount,region
Alice,alice@example.com,1200,US
Bob,bob@example.com,900,EU
Carol,carol@example.com,1800,APAC
CSV

curl -sS -X POST "${RUNTIME_URL}/packages/${CSV_PKG_URL}/execute" \
  -H 'Content-Type: application/json' \
  -d "{\"input\":{\"text\":$(jq -Rs . < /tmp/sales.csv)}}" \
  > /tmp/csv_parse.json
```

2. 校验解析结果。

```bash
curl -sS -X POST "${RUNTIME_URL}/packages/${VALIDATOR_PKG_URL}/execute" \
  -H 'Content-Type: application/json' \
  -d "{\"input\":$(jq '.data.output.rows // .data.output.data.rows // .data.rows' /tmp/csv_parse.json),\"options\":{\"validation_mode\":\"report-only\",\"required_fields\":[\"name\",\"email\",\"amount\"],\"custom_rules\":[{\"field\":\"email\",\"rule\":\"email\"},{\"field\":\"amount\",\"rule\":\"numeric\"}]}}" \
  > /tmp/csv_validate.json
```

3. 在 Runtime 文件输出根目录下持久化校验响应（`reports/maitask-csv-validation-report.json`）。

```bash
curl -sS -X POST "${RUNTIME_URL}/output" \
  -H 'Content-Type: application/json' \
  -d "{\"adapter\":\"file\",\"data\":$(cat /tmp/csv_validate.json),\"config\":{\"path\":\"reports/maitask-csv-validation-report.json\",\"format\":\"json\"}}" \
  > /tmp/csv_output_response.json
jq . /tmp/csv_output_response.json
```

## 验证

```bash
jq -e '.success == true and .data.output.success == true' /tmp/csv_parse.json
jq -e '.success == true and .data.output.success == true' /tmp/csv_validate.json
jq -e '.success == true and .data.status == "sent"' /tmp/csv_output_response.json
jq -e '.success == true and .data.output.success == true' "${OUTPUT_ROOT}/reports/maitask-csv-validation-report.json"
```

## 边界说明

- 本示例主要验证 Runtime 编排与适配器链路。
- 调度、策略与租户治理由 Plane 负责。
