# Contributing

This repository hosts the [MCP registry](https://registry.modelcontextprotocol.io)
metadata (`server.json`) for You.com's **hosted** MCP server at
`https://api.you.com/mcp`. It contains no server code — the server is operated
by You.com and its source is not published here.

## Pull requests

We **do not accept pull requests from outside contributors.** The files in
this repository are maintained by the You.com team and are kept in sync with
our hosted service. Pull requests opened by non-maintainers will be closed
without review.

If you spot a problem in this repository or with the hosted server, please
**file an issue** instead.

## Issues

Issues are welcome. Before filing:

1. Search [existing issues](https://github.com/youdotcom-oss/mcp/issues) to
   avoid duplicates.
2. Use the provided issue template.
3. Include the endpoint you used (`https://api.you.com/mcp`, `/finance`,
   `/research`, or `/free`), your MCP client and version, and any relevant
   logs. Redact API keys and personal data.

For account, billing, or API-key help, contact
[support@you.com](mailto:support@you.com) instead of opening an issue.

## For maintainers

- `server.json` is the published registry record. Bump its `version` and
  publish it via the **Registry: publish io.github.youdotcom-oss/mcp**
  GitHub Actions workflow (`workflow_dispatch`).
- `README.md` documents the hosted endpoints.
