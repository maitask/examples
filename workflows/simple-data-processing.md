# Simple Data Processing

[English](simple-data-processing.md) | [中文](simple-data-processing_zh-CN.md)

Minimal Runtime smoke test using one parser and one output adapter.

## Scope

- Uses Runtime HTTP API only (`:18182`)
- Verifies package execution + output adapter write path
- No Plane auth, billing, or frontend dependencies

## Prerequisites

```bash
RUNTIME_URL="http://127.0.0.1:18182"
OUTPUT_ROOT="${MAITASK_OUTPUT_ADAPTER_ROOT:-${TMPDIR:-/tmp}/maitask-output}"
CSV_PKG='@maitask/csv-parser'
CSV_PKG_URL='@maitask%2Fcsv-parser'
```

When `SERVICE_AUTH_ENABLED=true`, include the four service HMAC headers (`X-Service-ID`, `X-Timestamp`, `X-Request-Nonce`, `X-Signature`) on direct Runtime HTTP calls, or execute packages through Plane (`http://127.0.0.1:18181`).

Check package availability on Runtime:

```bash
curl -sS "${RUNTIME_URL}/packages/${CSV_PKG_URL}" | jq
```

## Steps

1. Parse inline CSV.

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

2. Persist the execution response under Runtime's configured file adapter root (`reports/maitask-simple-output.json`).

```bash
curl -sS -X POST "${RUNTIME_URL}/output" \
  -H 'Content-Type: application/json' \
  -d "{\"adapter\":\"file\",\"data\":$(cat /tmp/simple_parse_response.json),\"config\":{\"path\":\"reports/maitask-simple-output.json\",\"format\":\"json\"}}" \
  > /tmp/simple_output_response.json
jq . /tmp/simple_output_response.json
```

## Verification

```bash
jq -e '.success == true and .data.output.success == true' /tmp/simple_parse_response.json
jq -e '.success == true and .data.status == "sent"' /tmp/simple_output_response.json
jq -e '.success == true and .data.output.success == true' "${OUTPUT_ROOT}/reports/maitask-simple-output.json"
```

## Limits

- This is a Runtime-only validation path.
- For production API governance and auth, execute through Plane.
