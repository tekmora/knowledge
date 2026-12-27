# Status and roadmap

Archeion has no tagged release yet. [Build the local server](getting-started.md)
with Go and Git to search a worktree from an MCP client.

## Available from source

- **Local search.** The read-only server returns file paths, line ranges and
  hashes. A registry is optional for worktree search.
- **Registry and review.** The [registry tools](tools.md) discover dependencies,
  track official sources and prepare records for review. A registry supplied
  by hand always reports `partial`. Full authority requires a verified signed
  generation.
- **Retrieval.** The offline compilers turn reviewed sources into snapshots,
  evidence and a searchable index. The engine supports lexical ranking and
  hybrid experiments with externally supplied vectors.

The tools live in separate Go modules and Python scripts under
[`tools/`](../tools/). There is no single release package.

## Under consideration

The design notes describe proposals. They do not set a release date.

- [Agent provisioning](DESIGN-dogfood-provisioning.md) would select sources and
  MCP tools for each task before an agent starts.
- [A shared knowledge store](DESIGN-knowledge-substrate.md) would let agents
  reuse verified findings and revisit them when the source changes.

## Retired chart

The [kb-mcp Helm chart](../apps/ai/kb-mcp/README.md) remains as historical
source. Its Python FastMCP server exposed an Open WebUI knowledge base,
plus read-only research tools behind MCPO, using SSE and Streamable HTTP.
The chart is retired. Use the [Go MCP server](../tools/knowledge-mcp/README.md)
for new integrations.
