# Hacker News 日报推送到 Telegram

[English](intelligence-briefing.md) | [中文](intelligence-briefing_zh-CN.md)

从 Hacker News 定时生成可发布的日报，使用 OpenAI 兼容模型撰写，并通过已保存的 Telegram 适配器投递到频道。

## 范围

- Plane 工作流与计划任务编排
- 包：`@maitask/hackernews-crawler`、`@maitask/intelligence-briefing`
- 输出适配器：`telegram`

## 包链路

```text
Schedule
  -> Hacker News Crawler
  -> Hacker News 日报
  -> Telegram output adapter
```

控制台模板名称为 **Hacker News Daily**。有官方包 schema 时，通过表单配置节点，而不是手写 JSON。

## Hacker News 节点

Package：`@maitask/hackernews-crawler`

输入模式：static。

```json
{
  "storyType": "top",
  "limit": 30,
  "includeComments": true,
  "commentLimit": 5,
  "commentDepth": 1
}
```

## Hacker News 日报节点

Package：`@maitask/intelligence-briefing`

输入模式：upstream。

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

API key 通过节点表单、Plane secrets 或 Runtime context 注入，不写入示例或包元数据。开启 AI 撰写时，包在模型失败时直接失败，不会改发摘录式残稿。

发布正文是面向读者的文章：日期标题、导语、编号条目，以及每条的来源 URL。不含执行状态、生成时间、信号强度或「需要 AI 分析」这类提示。

## Telegram 适配器

创建已保存的用户适配器。Telegram 默认使用 HTML。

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

保持 `include_execution_header` 关闭或未设置。Plane 只发送已发布的日报正文，省略适配器标题、状态和生成时间。

将日报节点连接到 Adapter 节点，并选择已保存的 Telegram 适配器。

## 计划任务

为工作流创建普通 cron 计划，例如 `0 9 * * *`，时区与频道受众一致。

## 去重

`@maitask/intelligence-briefing` 会返回 `metadata.next_dedupe_state` 和 `data.items[0].data.nextDedupeState`。Runtime 会在执行边界剥离 `data.items`、`data.summary` 和 `metadata` 之外的顶层 `data.*` 字段，因此请保存 `metadata.next_dedupe_state`（或 `data.items[0].data.nextDedupeState`）并在下次运行传入 `dedupe.seen`。没有持久化状态时，包仍会做单次运行内去重。

## 验证

- 爬虫节点返回 `success: true`，并在 `data.items` 中包含抓取条目。
- 日报节点返回 `metadata.channel_message` 与 `data.items`（包含 `data.items[0].data.briefing.message`；Runtime 会在 `/execute` 边界剥离顶层 `data.briefing`）作为发布稿，并包含来源 URL。
- Telegram 投递结果记录在执行输出元数据中。
- 频道只收到一篇文章，开头不应是适配器标题、`状态` 或 `生成时间`。
