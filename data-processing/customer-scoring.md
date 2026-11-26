# Customer Scoring

[English](customer-scoring.md) | [中文](customer-scoring_zh-CN.md)

Scoring flow: validate input with Runtime package, then generate deterministic scores.

## Scope

- Runtime package execution (`@maitask/data-validator`)
- Deterministic scoring via local transformation
- File output adapter for report persistence

## Prerequisites

```bash
RUNTIME_URL="http://127.0.0.1:18182"
OUTPUT_ROOT="${MAITASK_OUTPUT_ADAPTER_ROOT:-${TMPDIR:-/tmp}/maitask-output}"
VALIDATOR_PKG='@maitask/data-validator'
VALIDATOR_PKG_URL='@maitask%2Fdata-validator'
```

When `SERVICE_AUTH_ENABLED=true`, include the four service HMAC headers (`X-Service-ID`, `X-Timestamp`, `X-Request-Nonce`, `X-Signature`) on direct Runtime HTTP calls, or execute packages through Plane (`http://127.0.0.1:18181`).

Check package availability on Runtime:

```bash
curl -sS "${RUNTIME_URL}/packages/${VALIDATOR_PKG_URL}" | jq
```

## Steps

1. Prepare sample customers.

```bash
cat > /tmp/customers.json <<'JSON'
[
  {"customer_id":"C001","transactions":35,"total_amount":8200,"days_since_last":8},
  {"customer_id":"C002","transactions":6,"total_amount":560,"days_since_last":120},
  {"customer_id":"C003","transactions":18,"total_amount":3100,"days_since_last":42}
]
JSON
```

2. Validate required fields and basic numeric format.

```bash
curl -sS -X POST "${RUNTIME_URL}/packages/${VALIDATOR_PKG_URL}/execute" \
  -H 'Content-Type: application/json' \
  -d "{\"input\":$(cat /tmp/customers.json),\"options\":{\"validation_mode\":\"strict\",\"required_fields\":[\"customer_id\",\"transactions\",\"total_amount\",\"days_since_last\"],\"custom_rules\":[{\"field\":\"transactions\",\"rule\":\"numeric\"},{\"field\":\"total_amount\",\"rule\":\"numeric\"}]}}" \
  > /tmp/customer_validation.json
```

3. Compute score and tier.

```bash
jq 'map(. + {
  score: ((.transactions * 1.2) + (.total_amount / 200) - (.days_since_last * 0.3)) | floor,
  tier: (
    ((.transactions * 1.2) + (.total_amount / 200) - (.days_since_last * 0.3)) as $s |
    if $s >= 80 then "A"
    elif $s >= 50 then "B"
    else "C" end
  )
})' /tmp/customers.json > /tmp/customer_scoring_result.json
```

4. Persist scored output under Runtime's configured file adapter root (`reports/customer-scoring-report.json`).

```bash
curl -sS -X POST "${RUNTIME_URL}/output" \
  -H 'Content-Type: application/json' \
  -d "{\"adapter\":\"file\",\"data\":$(cat /tmp/customer_scoring_result.json),\"config\":{\"path\":\"reports/customer-scoring-report.json\",\"format\":\"json\"}}" \
  > /tmp/customer_output_response.json
jq . /tmp/customer_output_response.json
```

## Verification

```bash
jq -e '.success == true and .data.output.success == true' /tmp/customer_validation.json
jq -e 'length > 0' /tmp/customer_scoring_result.json
jq -e '.success == true and .data.status == "sent"' /tmp/customer_output_response.json
jq -e 'length > 0 and .[0].score != null' "${OUTPUT_ROOT}/reports/customer-scoring-report.json"
```

## Production Note

For multi-tenant and auditable scoring logic, publish scorer package metadata in Plane and execute via Plane-managed workflows.
