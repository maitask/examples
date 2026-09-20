# Research And Deliver

[English](research-and-deliver.md) | [中文](research-and-deliver_zh-CN.md)

Search the web, write sourced copy with a bounded agent loop, and deliver the
article through a saved adapter.

## Scope

- Plane workflow orchestration
- Agent node with allowed packages `@maitask/web-search` and
  `@maitask/document-intelligence`
- Planner package `@maitask/openai`
- Output adapter selected in the console

## Package Chain

```text
Manual trigger or schedule
  -> Agent
       planner: @maitask/openai
       tools:   @maitask/web-search
                @maitask/document-intelligence
  -> Adapter
  -> Completion
```

The console template is **Research and deliver**. Configure the agent through
the node form. Do not paste provider keys into this example.

## Agent Node

Type: `agent`

```json
{
  "goal_source": "upstream",
  "language": "zh-CN",
  "max_steps": 8,
  "allowed_packages": [
    { "package_name": "@maitask/web-search", "package_version": "0.1.2" },
    { "package_name": "@maitask/document-intelligence", "package_version": "1.0.0" }
  ],
  "ai": {
    "model": "gpt-5.5",
    "baseUrl": "https://provider.example.com/v1"
  },
  "output": {
    "includeSources": true,
    "maxCharacters": 4000
  }
}
```

Provide the API key in the agent form. Plane redacts it on read. The planner
may call only the allowlist. Each tool call is a child execution and settles
its own credits, including model tokens.

The published `metadata.channel_message` is the reader-facing article: title,
body, and source lines. It does not include execution status or generation time.

## Adapter

Connect the agent node to an Adapter node and select a saved bot adapter.
Leave `include_execution_header` unset or `false`.

## Draft Generation

The console **Generate draft** action calls `POST /workflows/drafts` with a
description and the same class of model credentials. Plane injects the official
catalog. Review the proposed graph, then confirm to create or apply it.

## Verification

- The agent node returns `success: true` with `metadata.channel_message`.
- Citations include titles and URLs from retrieved sources.
- The adapter delivers the published article without an execution header.
- A missing API key, invalid planner JSON, an allowlist miss, or the step limit
  fails the node instead of publishing a stub.
