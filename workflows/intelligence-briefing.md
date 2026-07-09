# Intelligence Briefing to Telegram

[English](intelligence-briefing.md) | [中文](intelligence-briefing_zh-CN.md)

Generate a recurring intelligence briefing from Hacker News, analyze it with an OpenAI-compatible provider, and deliver the result through a saved Telegram output adapter.

## Scope

- Plane workflow and schedule orchestration
- Packages: `@maitask/hackernews-crawler`, `@maitask/intelligence-briefing`
- Output adapter: `telegram`

## Package Chain

```text
Schedule
  -> Hacker News Crawler
  -> Intelligence Briefing
  -> Telegram output adapter
```

## Hacker News Node

Package:

```text
@maitask/hackernews-crawler
```

Input:

```json
{
  "storyType": "top",
  "limit": 30,
  "includeComments": true,
  "commentLimit": 5,
  "commentDepth": 1
}
```

## Intelligence Briefing Node

Package:

```text
@maitask/intelligence-briefing
```

Input mode: upstream.

Config:

```json
{
  "analysis": {
    "profile": "forecast",
    "targetLanguage": "zh-CN",
    "depth": "standard",
    "focus": [
      "technology adoption",
      "economic impact",
      "risk signals",
      "second-order effects"
    ]
  },
  "selection": {
    "maxItems": 8,
    "minScore": 80
  },
  "dedupe": {
    "windowHours": 72,
    "seen": []
  },
  "output": {
    "format": "channel_message",
    "maxCharacters": 3500,
    "includeSources": true
  }
}
```

Options:

```json
{
  "apiKey": "openai-compatible-api-key",
  "baseUrl": "https://provider.example.com/v1",
  "model": "provider-model",
  "temperature": 0.2,
  "maxTokens": 1800
}
```

Use Plane secrets or runtime context for real credentials. Do not store provider keys in workflow examples or package metadata.

## Telegram Adapter

Create a saved user adapter:

```json
{
  "type": "telegram",
  "config": {
    "bot_token": "telegram-bot-token",
    "chat_id": "-1000000000000",
    "parse_mode": "none",
    "disable_web_page_preview": true,
    "disable_notification": false,
    "include_result": true,
    "max_chars": 3900
  }
}
```

Connect the Intelligence Briefing node to an Adapter node and select the saved Telegram adapter.

## Schedule

Use a normal cron schedule for the workflow, for example:

```text
0 9 * * *
```

Set the timezone to the channel audience's operating timezone.

## Deduplication

`@maitask/intelligence-briefing` returns `data.nextDedupeState`. Store that value if the workflow needs cross-run duplicate suppression. Without stored state, the package still performs in-run deduplication and can filter explicitly supplied `dedupe.seen` keys.

## Verification

- The Hacker News node returns `success: true`.
- The Intelligence Briefing node returns `data.briefing.message`.
- The Telegram adapter delivery result is recorded in the execution output metadata.
- The channel receives one concise briefing message with source links.
