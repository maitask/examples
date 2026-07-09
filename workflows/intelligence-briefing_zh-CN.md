# 情报简报推送到 Telegram

[English](intelligence-briefing.md) | [中文](intelligence-briefing_zh-CN.md)

从 Hacker News 定时生成情报简报，使用 OpenAI 兼容供应商进行分析与翻译，并通过已保存的 Telegram 输出适配器投递到频道。

## 范围

- Plane 工作流与计划任务编排
- 包：`@maitask/hackernews-crawler`、`@maitask/intelligence-briefing`
- 输出适配器：`telegram`

## 包链路

```text
Schedule
  -> Hacker News Crawler
  -> Intelligence Briefing
  -> Telegram output adapter
```

## Hacker News 节点

Package：

```text
@maitask/hackernews-crawler
```

Input：

```json
{
  "storyType": "top",
  "limit": 30,
  "includeComments": true,
  "commentLimit": 5,
  "commentDepth": 1
}
```

## Intelligence Briefing 节点

Package：

```text
@maitask/intelligence-briefing
```

输入模式：upstream。

Config：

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

Options：

```json
{
  "apiKey": "openai-compatible-api-key",
  "baseUrl": "https://provider.example.com/v1",
  "model": "provider-model",
  "temperature": 0.2,
  "maxTokens": 1800
}
```

真实凭据应通过 Plane secrets 或 Runtime context 注入，不写入示例、包元数据或仓库文件。

## Telegram 适配器

创建已保存的用户适配器：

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

将 Intelligence Briefing 节点连接到 Adapter 节点，并选择已保存的 Telegram 适配器。

## 计划任务

为工作流创建普通 cron 计划，例如：

```text
0 9 * * *
```

时区应与频道目标受众的工作时区一致。

## 去重

`@maitask/intelligence-briefing` 会返回 `data.nextDedupeState`。如果需要跨运行去重，需要保存该值并在下一次运行传入 `dedupe.seen`。如果没有持久化状态，包仍会进行单次运行内去重，并过滤显式传入的 `dedupe.seen` key。

## 验证

- Hacker News 节点返回 `success: true`。
- Intelligence Briefing 节点返回 `data.briefing.message`。
- Telegram 适配器投递结果记录在执行输出元数据中。
- 频道收到一条包含来源链接的简洁简报消息。
