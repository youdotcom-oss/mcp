# You.com MCP Server

[![version](https://img.shields.io/badge/version-4.3.0-blue.svg)](https://registry.modelcontextprotocol.io/?q=io.github.youdotcom-oss%2Fmcp)

You.com's MCP server is **hosted** — connect any client that speaks
Streamable HTTP directly. No local install, no bridge process.

> The `@youdotcom-oss/mcp` npm package (STDIO bridge) is **deprecated**.
> Point your client at a hosted endpoint below instead.

## Endpoints

| Scope | URL | Auth |
| --- | --- | --- |
| Default tools | `https://api.you.com/mcp` | OAuth or API key |
| Finance | `https://api.you.com/mcp/finance` | OAuth or API key |
| Research | `https://api.you.com/mcp/research` | OAuth or API key |
| Free (keyless) | `https://api.you.com/mcp/free` | none |

## Authentication

The default, finance, and research endpoints accept **either**:

- **OAuth** — clients that support the MCP authorization flow discover the
  authorization server from the endpoint's protected-resource metadata and
  run the flow automatically. No API key required.
- **API key** — send your key as a bearer token:
  `Authorization: Bearer <YDC_API_KEY>`.

The free endpoint needs no authentication.

## Connect

### OAuth

Point the client at the endpoint and let it complete the OAuth flow:

```jsonc
{
  "mcpServers": {
    "you": { "url": "https://api.you.com/mcp" }
  }
}
```

The same applies to `https://api.you.com/mcp/finance` and
`https://api.you.com/mcp/research`.

### API key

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

### Free tier — no auth

```jsonc
{
  "mcpServers": {
    "you": { "url": "https://api.you.com/mcp/free" }
  }
}
```

The free endpoint is a separate keyless server with a constrained tool set:
`you-search` (only `query`, `count`, `freshness`, `highlights`), `you-extract`,
and `you-discover`.

Tool scoping is available on the authenticated endpoints via the `tools`
query parameter, e.g. `https://api.you.com/mcp?tools=you-search,you-finance`.

`?profile=free` on `/mcp` is a **307 redirect** to `/mcp/free` for backwards
compatibility — point keyless clients at `/mcp/free` directly.

## Tools

The default endpoint exposes:

- `you-search` — web search
- `you-extract` — page and content extraction
- `you-balance` — account balance
- `you-discover` — agent and MCP discovery

The finance and research scopes add:

- `you-finance`
- `you-research`

The keyless free endpoint exposes a constrained subset: `you-search`,
`you-extract`, and `you-discover`.

## Links

- API keys: [you.com/platform/api-keys](https://you.com/platform/api-keys)
- Platform docs: [documentation.you.com](https://documentation.you.com)
- MCP registry listing: [`io.github.youdotcom-oss/mcp`](https://registry.modelcontextprotocol.io/?q=io.github.youdotcom-oss%2Fmcp)
- Issues: [github.com/youdotcom-oss/mcp/issues](https://github.com/youdotcom-oss/mcp/issues)
- Support: support@you.com

## License

MIT — see [LICENSE](./LICENSE).
