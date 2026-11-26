# 简易数据处理

[English](simple-data-processing.md) | [中文](simple-data-processing_zh-CN.md)

使用一个解析包和一个输出适配器完成最小 Runtime 冒烟验证。

## 适用范围

- 仅使用 Runtime HTTP API（`:18182`）
- 验证包执行链路与输出适配器写入链路
- 不依赖 Plane 鉴权、计费或前端

## 前置条件

```bash
RUNTIME_URL="http://127.0.0.1:18182"
OUTPUT_ROOT="${MAITASK_OUTPUT_ADAPTER_ROOT:-${TMPDIR:-/tmp}/maitask-output}"
CSV_PKG='@maitask/csv-parser'
CSV_PKG_URL='@maitask%2Fcsv-parser'
```

若启用了 `SERVICE_AUTH_ENABLED=true`，直接调用 Runtime HTTP API 需携带四个服务签名头（`X-Service-ID`、`X-Timestamp`、`X-Request-Nonce`、`X-Signature`），或在受鉴权部署中通过 Plane（`http://127.0.0.1:18181`）发起执行。

检查包：

```bash
curl -sS "${RUNTIME_URL}/packages/${CSV_PKG_URL}" | jq
```

## 步骤

1. 解析内联 CSV。

```bash
cat > /tmp/simple_customers.csv <<'CSV'
name,email,age
Alice,alice@example.com,30
Bob,bob@example.com,27
CSV

curl -sS -X POST "${RUNTIME_URL}/packages/${CSV_PKG_URL}/execute" \
  -H 'Content-Type: application/json' \
  -d "{\"input\":{\"text\":$(jq -Rs . < /tmp/simple_customers.csv)}}" \
  > /tmp/simple_parse_response.json
```

2. 通过输出适配器接口将执行结果写入 Runtime 文件输出根目录（`reports/maitask-simple-output.json`）。

```bash
curl -sS -X POST "${RUNTIME_URL}/output" \
  -H 'Content-Type: application/json' \
  -d "{\"adapter\":\"file\",\"data\":$(cat /tmp/simple_parse_response.json),\"config\":{\"path\":\"reports/maitask-simple-output.json\",\"format\":\"json\"}}" \
  > /tmp/simple_output_response.json
jq . /tmp/simple_output_response.json
```

## 验证

```bash
jq -e '.success == true and .data.output.success == true' /tmp/simple_parse_response.json
jq -e '.success == true and .data.status == "sent"' /tmp/simple_output_response.json
jq -e '.success == true and .data.output.success == true' "${OUTPUT_ROOT}/reports/maitask-simple-output.json"
```

## 边界说明

- 本示例仅覆盖 Runtime 本地能力。
- 生产环境的 API 治理与鉴权请通过 Plane。
