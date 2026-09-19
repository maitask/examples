# Hacker News Daily to Telegram

[English](intelligence-briefing.md) | [中文](intelligence-briefing_zh-CN.md)

Generate a published Hacker News Daily from current stories, write it with an OpenAI-compatible model, and deliver the article through a saved Telegram adapter.

## Scope

- Plane workflow and schedule orchestration
- Packages: `@maitask/hackernews-crawler`, `@maitask/intelligence-briefing`
- Output adapter: `telegram`

## Package Chain

```text
Schedule
  -> Hacker News Crawler
  -> Hacker News Daily
  -> Telegram output adapter
```

The console template is **Hacker News Daily**. Configure package options through the schema forms rather than raw JSON when the schema is present.

## Hacker News Node

Package: `@maitask/hackernews-crawler`

Input mode: static.

```json
{
  "storyType": "top",
  "limit": 30,
  "includeComments": true,
  "commentLimit": 5,
  "commentDepth": 1
}
```

## Hacker News Daily Node

Package: `@maitask/intelligence-briefing`

Input mode: upstream.

```json
{
  "analysis": {
    "profile": "forecast",
    "targetLanguage": "zh-CN",
    "depth": "standard"
  },
  "selection": {
    "maxItems": 5
  },
  "output": {
    "product": "hacker_news_daily",
    "format": "channel_message",
    "maxCharacters": 3500,
    "includeSources": true
  },
  "ai": {
    "enabled": true,
    "provider": "openai_compatible",
    "model": "provider-model",
    "baseUrl": "https://provider.example.com/v1"
  }
}
```

Provide the API key through the node form, Plane secrets, or Runtime context. Do not store provider keys in examples or package metadata. When AI writing is enabled, the package fails instead of publishing an extractive stub.

The published `message` is the reader-facing article: dated title, short lede, numbered stories, and a source URL for every story. It does not include execution status, generation time, signal-strength labels, or AI-availability notices.

## Telegram Adapter

Create a saved user adapter. Telegram HTML is the default parse mode.

```json
{
  "type": "telegram",
  "config": {
    "bot_token": "telegram-bot-token",
    "chat_id": "-1000000000000",
    "parse_mode": "HTML",
    "disable_web_page_preview": true,
    "include_result": true
  }
}
```

Leave `include_execution_header` unset or `false`. Plane sends the published Daily article and omits adapter title, status, and generated time.

Connect the Daily node to an Adapter node and select the saved Telegram adapter.

## Schedule

Use a normal cron schedule, for example `0 9 * * *`, in the channel audience's timezone.

## Deduplication

`@maitask/intelligence-briefing` returns `data.nextDedupeState`. Persist that value for cross-run suppression and pass it back as `dedupe.seen`. Without stored state, the package still deduplicates inside a single run.

## Verification

- The crawler node returns `success: true`.
- The Daily node returns `metadata.channel_message` (and `data.briefing.message`) as the published article, with source URLs.
- The Telegram delivery result is recorded in execution output metadata.
- The channel receives one article. It must not start with an adapter title, `状态`, or `生成时间`.
