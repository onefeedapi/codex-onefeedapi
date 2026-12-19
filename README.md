# OneFeedAPI for Codex

Inspect social data pricing, then plan a single page of public research. Community plugin maintained by OneFeedAPI.

```
codex plugin marketplace add onefeedapi/codex-onefeedapi
codex plugin add onefeedapi@onefeedapi-connectors
```

Restart the client. Node.js 20+ and npx are required. First use downloads the pinned [MCP bridge](https://www.npmjs.com/package/@onefeedapi/mcp/v/0.1.1).

Try without credentials

> Describe xiaohongshu.notes.comments.list. Show sort options and price. Do not run a live query.

> 只查抖音热榜的参数和单页限价，不执行付费请求。

Keep ONEFEED_API_KEY unset for discovery. Live operations require a dedicated restricted key in the MCP process environment. Never paste secrets into a prompt. Queries go to OneFeedAPI. Empty results and some failures can incur charges. Prompt instructions alone cannot enforce budgets. Keep tool approvals enabled and check receipts before retrying.

[Setup and pricing](https://onefeedapi.com/mcp/?utm_source=github&utm_medium=referral&utm_campaign=codex) · [API documentation](https://onefeedapi.com/docs/) · support@onefeedapi.com

**[让 Codex 先写测试样例](https://onefeedapi.com/integrations/codex/?utm_source=github&utm_medium=referral&utm_campaign=codex-onefeedapi&utm_content=field_note)**

可要求 Codex 为抖音视频详情生成本地测试数据，分别覆盖播放量为零和字段缺失。不要把密钥写入测试文件。

Ask Codex to test zero and missing view counts separately with local fixtures.
