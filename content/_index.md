---
title: tsvsheet.mcp
---

**tsvsheet.mcp** is the [Model Context Protocol](https://modelcontextprotocol.io) server for [tsvsheet](https://github.com/tsvsheet/tsvsheet). The `tsvsheet-mcp` binary exposes the [go-tsvsheet](https://github.com/tsvsheet/go-tsvsheet) engine as MCP tools. An agent evaluates an expression, checks a sheet for errors, explains a cell, or renders a `.tsvt`. AI agents work with spreadsheets through the same engine as every other frontend.

- Source: [tsvsheet/tsvsheet.mcp](https://github.com/tsvsheet/tsvsheet.mcp)
- Engine: [tsvsheet/go-tsvsheet](https://github.com/tsvsheet/go-tsvsheet)
- Language: [tsvsheet/tsvsheet](https://github.com/tsvsheet/tsvsheet)

## Instructions for an agent

The server tells a client, at initialize, what a `.tsvt` is and which tool answers which question. The same text prints on demand, so it can be read or piped into a configuration without starting a server:

```bash
tsvsheet-mcp --instructions
```

The text describes the scope of each tool, because the tool schemas already describe the parameters:

- `tsvsheet_check` does not validate references.
- A render result is a view of computed values, and no replacement for the source file.
- Comment and directive lines occupy no row. An address counts data rows, not physical lines.

## Tools

| Tool | Result |
|---|---|
| `tsvsheet_render` | the computed values as `tsv` (the default), `csv`, `html` or `markdown` |
| `tsvsheet_check` | the findings about a sheet, without a computation |
| `tsvsheet_explain` | the value of one cell, its formula, and the inputs that the formula reads |
| `tsvsheet_eval` | the value of one formula |

- A computed value that holds a TAB or a line break has no form in `tsv`. The tool refuses `tsv` for it, and the other formats show it.
- `html` and `markdown` show each value as text. A value cannot add markup to the result.
- `tsvsheet_check` reports each unknown function, each formula that Excel computes in another way, and each wrong or unused name. It also reports each view directive that the engine refuses, with its line.
- If a formula has more than one value, `tsvsheet_eval` returns each row of values.

## Start the server

```bash
tsvsheet-mcp
```

The client starts the server and owns its two streams. The server accepts no arguments. It stops when the client closes the input stream.
