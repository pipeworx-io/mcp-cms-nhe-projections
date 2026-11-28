# @pipeworx/cms-nhe-projections

CMS National Health Expenditure projections: read any of the ten-year outlook's 18 tables by row, section and year.

Part of [Pipeworx](https://pipeworx.io) — an MCP gateway connecting AI agents to 2054+ live data sources. This is an independent, unofficial integration — not affiliated with, endorsed by, or published by the upstream provider.

## Tools

- `cms_nhe_projection_table(table?, row?, section?, years?, year_from?, year_to?, limit?)` — with no arguments lists the tables; with a table number returns the matching rows. Table 18 carries nominal dollars, real dollars and price indexes by spending category (for example the Prescription Drugs price index for 2026 and 2027). Each value is marked projected or historical per the publisher's column marker.

## Auth

Keyless.

## Data sources

- Centers for Medicare & Medicaid Services (CMS), Office of the Actuary, National Health Expenditure Projections, projection tables.

The publisher issues the tables as a single small bundle of workbooks, replaced when each new projection year is released. The pack reads the current bundle on each request and answers from the one workbook asked for; nothing is stored. `data_as_of` is the publisher's last-modified date for the bundle. A table or row that does not exist answers `found:false` with the sections and sample labels that do.

## Quick Start

Add to your MCP client (Claude Desktop, Cursor, Windsurf, etc.):

```json
{
  "mcpServers": {
    "cms-nhe-projections": {
      "url": "https://gateway.pipeworx.io/cms-nhe-projections/mcp"
    }
  }
}
```

### What this endpoint actually serves

`tools/list` at `https://gateway.pipeworx.io/cms-nhe-projections/mcp` returns the tools in the table
above **plus the shared Pipeworx meta-tools** — `ask_pipeworx`,
`discover_tools`, `search_within`, `remember`/`recall` and the rest of the
gateway-wide set. So the tool count you see is larger than this table: a
single-pack endpoint currently lists roughly 30 shared tools alongside the
pack's own. The connection's `initialize` response states its exact scope, and
is the authoritative answer for a given day.

This is deliberate, not multiplexing by accident. The meta-tools are what let a
scoped connection answer a question this pack does not cover — via
`ask_pipeworx`, which routes across the whole catalog — without you adding a
second MCP server. There is currently no way to mount a pack endpoint without
them; if the extra schemas cost you more context than the routing is worth,
connect to the full gateway once rather than to several pack endpoints.

Or connect to the full Pipeworx gateway to get every pack's tools listed
directly, instead of just this one's:

```json
{
  "mcpServers": {
    "pipeworx": {
      "url": "https://gateway.pipeworx.io/mcp"
    }
  }
}
```

Both URLs reach the same gateway and the same 2054+ data sources. The
only difference is which pack's tools are listed **directly**; `ask_pipeworx`
reaches all of them from either one.

## No MCP client? Call it over HTTP

```bash
curl -X POST https://gateway.pipeworx.io/v1/tools/cms_nhe_projection_table \
  -H 'Content-Type: application/json' \
  -d '{"table":18,"row":"prescription drugs","section":"price index","years":[2026,2027]}'
```

No account needed for the first calls. Inspect any tool: `GET https://gateway.pipeworx.io/v1/tools/cms_nhe_projection_table`. Find one: `POST https://gateway.pipeworx.io/v1/tools/search_packs` with `{"query":"..."}`.

## Run it from npm

`@pipeworx/mcp-cms-nhe-projections` is a local stdio bridge to the Pipeworx gateway: your MCP client
starts it with `npx`, and it forwards every call to the same
`https://gateway.pipeworx.io/cms-nhe-projections/mcp` endpoint shown above. It needs network access;
there is no offline mode.

```json
{
  "mcpServers": {
    "cms-nhe-projections": {
      "command": "npx",
      "args": ["-y", "@pipeworx/mcp-cms-nhe-projections"]
    }
  }
}
```

Without a key it calls anonymously, capped at 50 calls a day. A free account
raises that to 200 a day: get a key at https://pipeworx.io/signup and add
`"env": { "PIPEWORX_API_KEY": "<your key>" }` to the server entry.
The key is sent as a Bearer token, the same way a hosted connection sends it,
so calls are metered and billed exactly as they are there.

It lists **only** this pack's tools by default. Set `PIPEWORX_META_TOOLS=1` to
also list `ask_pipeworx` and the other gateway-wide tools.

Behind an HTTPS proxy: Node's built-in `fetch` does not read `HTTPS_PROXY` by
default. Newer Node releases honour it when `NODE_USE_ENV_PROXY=1` is set; check
your Node version's documentation.

## Using with ask_pipeworx

Instead of calling tools directly, you can ask questions in plain English —
this works on the pack endpoint above as well as on the full gateway:

```
ask_pipeworx({ question: "your question about Cms Nhe Projections data" })
```

The gateway picks the right tool and fills the arguments automatically.

## More

- [Docs and guides](https://pipeworx.io/docs)
- [pipeworx.io](https://pipeworx.io)

## License

MIT
