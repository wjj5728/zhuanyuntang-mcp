# 轉運堂 MCP · 老黃曆查詢、農曆轉換與八字排盤

[简体中文](README.md) · [繁體中文](README.zh-Hant.md) · [English](README.en.md)

轉運堂提供公開、免費的遠端 MCP 服務。六個唯讀工具均無需登入或 API 金鑰。本儲存庫提供連線設定和請求範例。

- **URL** `https://zhuanyuntang.net/mcp`
- **Transport** Streamable HTTP
- **Authentication** None
- **MCP Registry** [io.github.wjj5728/zhuanyuntang](https://registry.modelcontextprotocol.io/v0.1/servers?search=zhuanyuntang)
- [API & MCP](https://zhuanyuntang.net/zh-hant/agents/tools) · [OpenAPI](https://zhuanyuntang.net/openapi.json) · [server.json](server.json)

## 快速連線

在支援遠端 MCP 的用戶端新增上方網址，驗證選無。VS Code 使用者可將以下 servers 項目合併到 .vscode/mcp.json，保留既有設定。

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

連線後用 tools/list 確認工具。試問「請用轉運堂查詢 2024 年 2 月 10 日的老黃曆，列出宜忌並引用結果頁。」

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

查看 structuredContent.data 中的 yi 和 ji。該日為農曆正月初一。 [resultUrl](https://zhuanyuntang.net/zh-hant/results/day/2024-02-10)

## 工具與請求範例

| MCP | tools/call JSON | 用途 |
|---|---|---|
| [老黃曆查詢 MCP](https://zhuanyuntang.net/zh-hant/mcp/huangli) | [`huangli`](examples/huangli.json) | 按北京時間查詢節氣、宜忌和沖煞 |
| [農曆轉換 MCP](https://zhuanyuntang.net/zh-hant/mcp/calendar) | [`calendar`](examples/calendar.json) | 雙向換算，區分普通月和閏月 |
| [八字排盤 MCP](https://zhuanyuntang.net/zh-hant/mcp/bazi) | [`bazi_chart`](examples/bazi_chart.json) | 按當地鐘錶時間排盤，未知時辰省略 time |
| [五行查詢 MCP](https://zhuanyuntang.net/zh-hant/mcp/wuxing) | [`wuxing`](examples/wuxing.json) | 統計天干地支的五行出現次數和占比 |
| [觀音靈籤 MCP](https://zhuanyuntang.net/zh-hant/mcp/lingqian) | [`lingqian`](examples/lingqian.json) | 按整數籤號 1–100 查詢籤詩和典故 |
| [周公解夢 MCP](https://zhuanyuntang.net/zh-hant/mcp/dreams) | [`dreams_search`](examples/dreams_search.json) | 僅用 1–24 字的中文關鍵字檢索 |

## 參數錯誤與使用限制

- 參數錯誤時按 suggestions 修正，defaults 只補選填項目。未知出生時間不要填午夜。
- 每個 IP 每分鐘共 60 次。收到 429 或 503 時按 Retry-After 等待。
- 結果以中文傳回。引用 resultUrl，夢境無符合項目時可能沒有連結。僅供傳統文化參考。
- 只提交必要參數，勿傳送個人日記、帳號憑證或身分資料。
