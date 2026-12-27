---
hide:
  - navigation
  - toc
---
<!-- markdownlint-disable MD013 MD033 MD041 -->

<div class="vx-hero" markdown>

<div class="vx-hero__intro" markdown>

# Archeion

Give your coding agent read-only search over the documentation,
configuration and scripts in a Git worktree.
Check each answer against the file, lines and hash it cites.

[Get started](getting-started.md){ .md-button .md-button--primary }
[Explore the tools](tools.md){ .md-button }

</div>

<div class="vx-hero__command" markdown>

Build and run with Go 1.26 or later and Git, not on native Windows

```bash
git clone https://github.com/tekmora/knowledge
cd knowledge/tools/knowledge-mcp
go build -o archeion-knowledge-mcp .
./archeion-knowledge-mcp \
  -repository-root /path/to/your/repository
```

</div>

</div>

**Status** — [Build from source](roadmap.md). There’s no tagged release yet.

## Start here

<div class="vx-steps" markdown>

1. [Connect your MCP client](getting-started.md#connect-your-client) to the
   local server.
2. [Search the worktree](getting-started.md#check-a-result) for a phrase you
   know.
3. [Check what the search covers](getting-started.md#what-the-search-covers)
   before you rely on an empty result.

</div>

## What it does

<div class="grid cards" markdown>

- **[Knowledge registry](../tools/knowledge-registry/README.md)**

    Trace a dependency to its version, uses and official sources.

- **[Search engine](../tools/knowledge-retrieval/README.md)**

    Rank passages from reviewed sources and keep the original citations.

- **[MCP server](../tools/knowledge-mcp/README.md)**

    Let your agent search selected tracked files and read the matching lines.

- **[Evidence compiler](../tools/knowledge-evidence/README.md)**

    Verify the snapshot and trace each passage back to the original bytes.

</div>

## How it works

![The server indexes selected Git files and ranks passages for an MCP query. Each match includes the file, lines and hash.](assets/flow.light.svg#only-light)
![The server indexes selected Git files and ranks passages for an MCP query. Each match includes the file, lines and hash.](assets/flow.dark.svg#only-dark)
