# You.com MCP Server

You.com's MCP server is **hosted** — connect any client that speaks
Streamable HTTP directly. No local install, no bridge process.

> The `@youdotcom-oss/mcp` npm package (STDIO bridge) is **deprecated**.
> Point your client at a hosted endpoint below instead.

## Endpoints

| Scope | URL | Auth |
| --- | --- | --- |
| Default tools | `https://api.you.com/mcp` | `Authorization: Bearer <YDC_API_KEY>` (optional) |
| Finance | `https://api.you.com/mcp/finance` | optional Bearer |
| Research | `https://api.you.com/mcp/research` | optional Bearer |
| Free (keyless) | `https://api.you.com/mcp/free` | none |

The API key is optional. Omit it to use the keyless free tier.

## Connect

Most MCP clients accept a remote server entry:

```jsonc
{
  "mcpServers": {
    "you": {
      "url": "https://api.you.com/mcp",
      "headers": { "Authorization": "Bearer <YDC_API_KEY>" }
    }
  }
}
```

Free tier — no key, no signup:

```jsonc
{
  "mcpServers": {
    "you": { "url": "https://api.you.com/mcp/free" }
  }
}
```

Tool scoping is also available through query parameters, e.g.
`https://api.you.com/mcp?tools=you-search,you-finance` or
`https://api.you.com/mcp?profile=free`.

## Tools

The default endpoint exposes:

- `you-search` — web search
- `you-contents` — page and content extraction
- `you-balance` — account balance
- `you-discover` — agent and MCP discovery

The finance and research scopes add:

- `you-finance`
- `you-research`

## Links

- API keys: [you.com/platform/api-keys](https://you.com/platform/api-keys)
- Platform docs: [documentation.you.com](https://documentation.you.com)
- MCP registry listing: [`io.github.youdotcom-oss/mcp`](https://registry.modelcontextprotocol.io/?q=io.github.youdotcom-oss%2Fmcp)
- Issues: [github.com/youdotcom-oss/mcp/issues](https://github.com/youdotcom-oss/mcp/issues)
- Support: support@you.com

## License

MIT — see [LICENSE](./LICENSE).
