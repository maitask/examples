# Web Data Collection

[English](web-data-collection.md) | [中文](web-data-collection_zh-CN.md)

Collect public web data with network-enabled packages and persist a consolidated report.

## Scope

- Runtime HTTP API (`:18182`)
- Packages: `@maitask/hackernews-crawler`, `@maitask/web-search`
- Output adapter: `file`

## Prerequisites

- Runtime network policy must allow outbound requests.
- If needed, update Runtime config: `execution.allow_network=true` and `execution.allowed_hosts`.
- When `SERVICE_AUTH_ENABLED=true`, include the four service HMAC headers (`X-Service-ID`, `X-Timestamp`, `X-Request-Nonce`, `X-Signature`) on direct Runtime HTTP calls, or execute packages through Plane (`http://127.0.0.1:18181`).

```bash
RUNTIME_URL="http://127.0.0.1:18182"
OUTPUT_ROOT="${MAITASK_OUTPUT_ADAPTER_ROOT:-${TMPDIR:-/tmp}/maitask-output}"
HN_PKG='@maitask/hackernews-crawler'
HN_PKG_URL='@maitask%2Fhackernews-crawler'
SEARCH_PKG='@maitask/web-search'
SEARCH_PKG_URL='@maitask%2Fweb-search'
```

Check packages on Runtime:

```bash
curl -sS "${RUNTIME_URL}/packages/${HN_PKG_URL}" | jq
curl -sS "${RUNTIME_URL}/packages/${SEARCH_PKG_URL}" | jq
```

## Steps

1. Fetch Hacker News top stories.

```bash
curl -sS -X POST "${RUNTIME_URL}/packages/${HN_PKG_URL}/execute" \
  -H 'Content-Type: application/json' \
  -d '{"input":{"storyType":"top","limit":10,"includeComments":false}}' \
  > /tmp/hn_result.json
```

2. Run web search.

```bash
curl -sS -X POST "${RUNTIME_URL}/packages/${SEARCH_PKG_URL}/execute" \
  -H 'Content-Type: application/json' \
  -d '{"input":{"query":"Maitask runtime API","engine":"duckduckgo","limit":10,"language":"en","region":"us"}}' \
  > /tmp/search_result.json
```

3. Build a consolidated report.

```bash
jq -n \
  --arg generated_at "$(date -u +%Y-%m-%dT%H:%M:%SZ)" \
  --argjson hn "$(cat /tmp/hn_result.json)" \
  --argjson search "$(cat /tmp/search_result.json)" \
  '{generated_at:$generated_at,hackernews:$hn,web_search:$search}' \
  > /tmp/web_collection_report.json
```

4. Persist report under Runtime's configured file adapter root (`reports/maitask-web-report.json`).

```bash
curl -sS -X POST "${RUNTIME_URL}/output" \
  -H 'Content-Type: application/json' \
  -d "{\"adapter\":\"file\",\"data\":$(cat /tmp/web_collection_report.json),\"config\":{\"path\":\"reports/maitask-web-report.json\",\"format\":\"json\"}}" \
  > /tmp/web_output_response.json
jq . /tmp/web_output_response.json
```

## Verification

```bash
jq -e '.success == true and .data.output.success == true' /tmp/hn_result.json
jq -e '.success == true and .data.output.success == true' /tmp/search_result.json
jq -e '.success == true and .data.status == "sent"' /tmp/web_output_response.json
jq -e '.hackernews.success == true and .hackernews.data.output.success == true and .web_search.success == true and .web_search.data.output.success == true' "${OUTPUT_ROOT}/reports/maitask-web-report.json"
```

## Limits

- External provider behavior can change over time (result count, ranking, latency).
- For user-facing execution APIs, route requests through Plane.
