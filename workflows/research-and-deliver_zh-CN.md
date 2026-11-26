# 研究并投递

[English](research-and-deliver.md) | [中文](research-and-deliver_zh-CN.md)

通过有界 Agent 循环检索网页、写出带来源的文稿，再经已保存适配器投递。

## 范围

- Plane 工作流编排
- Agent 节点允许包：`@maitask/web-search`、`@maitask/document-intelligence`
- 规划包：`@maitask/openai`
- 输出适配器在控制台中选择

## 包链路

```text
手动触发或定时
  -> Agent
       规划: @maitask/openai
       工具: @maitask/web-search
             @maitask/document-intelligence
  -> 适配器
  -> 完成
```

控制台模板为 **研究并投递**。在节点表单中配置 Agent，不要把提供商密钥写进本示例。

## Agent 节点

类型：`agent`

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

在 Agent 表单中填写 API 密钥。Plane 在读取时会脱敏。规划器只能调用允许名单中的包。每次工具调用都是子执行，并独立结算积分（含模型 token）。

发布文稿在 `metadata.channel_message`：标题、正文和来源行，不含执行状态或生成时间。

## 适配器

将 Agent 节点连接到适配器节点，并选择已保存的机器人适配器。`include_execution_header` 保持未设置或 `false`。

## 草稿生成

控制台的 **生成草稿** 会传入描述和同类模型凭据并调用 `POST /workflows/drafts`，Plane 注入官方包目录。审阅提案图后，再确认创建或应用到画布。

## 验证

- Agent 节点返回 `success: true`，并带有 `metadata.channel_message`
- citations 包含检索来源的标题和 URL
- 适配器投递发布文稿，不含执行头
- 缺少密钥、规划 JSON 无效、超出允许名单或达到步数上限时，节点失败而不是发布占位内容
