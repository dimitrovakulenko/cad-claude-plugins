# Dmytro Prototypes — Claude plugins

CAD tools for Claude. Add the marketplace once and all four appear.

In Claude Code:

```
/plugin marketplace add dimitrovakulenko/claude-plugins
```

In the Claude desktop app: **Plugins → Add → Add marketplace**, then paste
`dimitrovakulenko/claude-plugins`.

| Plugin | What it does | Runs |
| --- | --- | --- |
| **cad-control** | Drives a live AutoCAD session: queries and edits the drawing database, runs commands and AutoLISP, plots to PDF, captures the drawing. | Your machine. Needs AutoCAD 2025-2027 and Node.js 18+. |
| **cad-drawing** | Queries, renders and edits DWG drawings on the hosted service, with upload and storage. | Nothing to install. Sign in through the browser on first use. |
| **cad-drawing-local** | Queries, renders and edits DWG and DXF drawings in a local process. No AutoCAD, Docker or Python. | Your machine. Needs Node.js 18+. Drawings never leave it. |
| **dwg-mcp-server** | Read-only access to local DWG and DXF drawings. | Your machine. Needs Node.js 18+. |

`cad-drawing` and `cad-drawing-local` are two halves of the same product: the
first keeps your drawings on the server and can share them, the second keeps
them on your disk. `cad-control` is the only one that needs AutoCAD, because it
drives the real application rather than reading the file.

This repository is an index. Every plugin except `cad-drawing` lives in its own
repository and is fetched from there, so adding this marketplace tracks each of
them as its own source.

- Products and documentation: <https://dmytro-prototypes.net>
- Licence and privacy terms are published per product and ship inside each plugin.
