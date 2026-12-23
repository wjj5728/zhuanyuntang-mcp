# Zhuanyuntang MCP · Chinese almanac, lunar calendar and BaZi

[简体中文](README.md) · [繁體中文](README.zh-Hant.md) · [English](README.en.md)

Zhuanyuntang runs a free public MCP server with six read-only tools. No account or API key is required. This repository contains client configuration and example requests.

- **URL** `https://zhuanyuntang.net/mcp`
- **Transport** Streamable HTTP
- **Authentication** None
- **MCP Registry** [io.github.wjj5728/zhuanyuntang](https://registry.modelcontextprotocol.io/v0.1/servers?search=zhuanyuntang)
- [API & MCP](https://zhuanyuntang.net/en/agents/tools) · [OpenAPI](https://zhuanyuntang.net/openapi.json) · [server.json](server.json)

## Quick start

Add the URL above to a remote MCP client and choose no authentication. For VS Code, merge the server entry below into .vscode/mcp.json, preserving existing entries.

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

After initialization, check tools/list. Try “Use Zhuanyuntang to look up the Chinese almanac for February 10, 2024. List customary activities and cite the result page.”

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

Read yi and ji in structuredContent.data. The example date is Lunar New Year’s Day. [resultUrl](https://zhuanyuntang.net/en/results/day/2024-02-10)

## Tools and sample requests

| MCP | tools/call JSON | Use |
|---|---|---|
| [Chinese almanac MCP](https://zhuanyuntang.net/en/mcp/huangli) | [`huangli`](examples/huangli.json) | Solar terms and customary activities by Beijing date |
| [Lunar calendar conversion MCP](https://zhuanyuntang.net/en/mcp/calendar) | [`calendar`](examples/calendar.json) | Convert in both directions, including leap months |
| [BaZi chart MCP](https://zhuanyuntang.net/en/mcp/bazi) | [`bazi_chart`](examples/bazi_chart.json) | Use local clock time. Omit time for three pillars |
| [Five Elements MCP](https://zhuanyuntang.net/en/mcp/wuxing) | [`wuxing`](examples/wuxing.json) | Counts and percentages for visible stems and branches |
| [Guanyin lots MCP](https://zhuanyuntang.net/en/mcp/lingqian) | [`lingqian`](examples/lingqian.json) | Retrieve the verse and story by lot number (1–100) |
| [Dream symbols MCP](https://zhuanyuntang.net/en/mcp/dreams) | [`dreams_search`](examples/dreams_search.json) | Search by a Chinese keyword of 1–24 characters |

## Errors and limits

- Use suggestions to correct invalid arguments. Apply defaults only to optional fields. Omit an unknown birth time instead of guessing midnight.
- The shared limit is 60 requests per IP per minute. For HTTP 429 or 503, wait as directed by Retry-After.
- Results are in Chinese and intended for cultural reference. Cite resultUrl when present. An empty dream search may omit the link.
- Send only the required inputs. Keep private journals, credentials and identifying details out of requests.
