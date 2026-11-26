# CSV Processing Pipeline

[English](csv-processing-pipeline.md) | [中文](csv-processing-pipeline_zh-CN.md)

CSV pipeline example using parser + validator + file output.

## Scope

- Runtime HTTP API (`:18182`)
- Packages: `@maitask/csv-parser`, `@maitask/data-validator`
- Output adapter: `file`

## Prerequisites

```bash
RUNTIME_URL="http://127.0.0.1:18182"
OUTPUT_ROOT="${MAITASK_OUTPUT_ADAPTER_ROOT:-${TMPDIR:-/tmp}/maitask-output}"
CSV_PKG='@maitask/csv-parser'
CSV_PKG_URL='@maitask%2Fcsv-parser'
VALIDATOR_PKG='@maitask/data-validator'
VALIDATOR_PKG_URL='@maitask%2Fdata-validator'
```

When `SERVICE_AUTH_ENABLED=true`, include the four service HMAC headers (`X-Service-ID`, `X-Timestamp`, `X-Request-Nonce`, `X-Signature`) on direct Runtime HTTP calls, or execute packages through Plane (`http://127.0.0.1:18181`).

Check packages on Runtime:

```bash
curl -sS "${RUNTIME_URL}/packages/${CSV_PKG_URL}" | jq
curl -sS "${RUNTIME_URL}/packages/${VALIDATOR_PKG_URL}" | jq
```

## Steps

1. Parse CSV.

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

2. Validate parsed rows.

```bash
curl -sS -X POST "${RUNTIME_URL}/packages/${VALIDATOR_PKG_URL}/execute" \
  -H 'Content-Type: application/json' \
  -d "{\"input\":$(jq '.data.output.rows // .data.output.data.rows // .data.rows' /tmp/csv_parse.json),\"options\":{\"validation_mode\":\"report-only\",\"required_fields\":[\"name\",\"email\",\"amount\"],\"custom_rules\":[{\"field\":\"email\",\"rule\":\"email\"},{\"field\":\"amount\",\"rule\":\"numeric\"}]}}" \
  > /tmp/csv_validate.json
```

3. Persist validation response under Runtime's configured file adapter root (`reports/maitask-csv-validation-report.json`).

```bash
curl -sS -X POST "${RUNTIME_URL}/output" \
  -H 'Content-Type: application/json' \
  -d "{\"adapter\":\"file\",\"data\":$(cat /tmp/csv_validate.json),\"config\":{\"path\":\"reports/maitask-csv-validation-report.json\",\"format\":\"json\"}}" \
  > /tmp/csv_output_response.json
jq . /tmp/csv_output_response.json
```

## Verification

```bash
jq -e '.success == true and .data.output.success == true' /tmp/csv_parse.json
jq -e '.success == true and .data.output.success == true' /tmp/csv_validate.json
jq -e '.success == true and .data.status == "sent"' /tmp/csv_output_response.json
jq -e '.success == true and .data.output.success == true' "${OUTPUT_ROOT}/reports/maitask-csv-validation-report.json"
```

## Limits

- This example validates runtime orchestration and adapter flow only.
- Scheduling, policy, and tenant governance belong to Plane.
