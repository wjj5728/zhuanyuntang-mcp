# 转运堂 MCP · 老黄历查询、农历转换与八字排盘

[简体中文](README.md) · [繁體中文](README.zh-Hant.md) · [English](README.en.md)

转运堂提供公开、免费的远程 MCP 服务。六个只读工具均无需登录或 API 密钥。本仓库提供接入配置和请求示例。

- **URL** `https://zhuanyuntang.net/mcp`
- **Transport** Streamable HTTP
- **Authentication** None
- **MCP Registry** [io.github.wjj5728/zhuanyuntang](https://registry.modelcontextprotocol.io/v0.1/servers?search=zhuanyuntang)
- [API & MCP](https://zhuanyuntang.net/agents/tools) · [OpenAPI](https://zhuanyuntang.net/openapi.json) · [server.json](server.json)

## 快速接入

在支持远程 MCP 的客户端添加上方地址，认证选无。VS Code 用户可将以下 servers 条目合并到 .vscode/mcp.json，保留已有配置。

```json
{
  "servers": {
    "zhuanyuntang": {
      "type": "http",
      "url": "https://zhuanyuntang.net/mcp"
    }
  }
}
```

连接后用 tools/list 确认工具。试问「请用转运堂查询 2024 年 2 月 10 日的老黄历，列出宜忌并引用结果页。」

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "method": "tools/call",
  "params": {
    "name": "huangli",
    "arguments": {
      "date": "2024-02-10"
    }
  }
}
```

查看 structuredContent.data 中的 yi 和 ji。该日为农历正月初一。 [resultUrl](https://zhuanyuntang.net/results/day/2024-02-10)

## 工具与请求示例

| MCP | tools/call JSON | 用途 |
|---|---|---|
| [老黄历查询 MCP](https://zhuanyuntang.net/mcp/huangli) | [`huangli`](examples/huangli.json) | 按北京时间查询节气、宜忌和冲煞 |
| [农历转换 MCP](https://zhuanyuntang.net/mcp/calendar) | [`calendar`](examples/calendar.json) | 双向换算，区分普通月和闰月 |
| [八字排盘 MCP](https://zhuanyuntang.net/mcp/bazi) | [`bazi_chart`](examples/bazi_chart.json) | 按当地钟表时间排盘，未知时辰省略 time |
| [五行查询 MCP](https://zhuanyuntang.net/mcp/wuxing) | [`wuxing`](examples/wuxing.json) | 统计天干地支的五行出现次数和占比 |
| [观音灵签 MCP](https://zhuanyuntang.net/mcp/lingqian) | [`lingqian`](examples/lingqian.json) | 按整数签号 1–100 查询签诗和典故 |
| [周公解梦 MCP](https://zhuanyuntang.net/mcp/dreams) | [`dreams_search`](examples/dreams_search.json) | 仅用 1–24 字的中文关键词检索 |

## 参数错误与使用限制

- 参数错误时按 suggestions 修正，defaults 只补可选项。未知出生时间不要填午夜。
- 每个 IP 每分钟共 60 次。收到 429 或 503 时按 Retry-After 等待。
- 结果以中文返回。引用 resultUrl，梦境无匹配时可能没有链接。仅供传统文化参考。
- 只提交必要参数，勿发送个人日记、账户凭据或身份资料。
