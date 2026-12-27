# Tools

Start with [the local server](getting-started.md) to search your own worktree.
For reviewed sources, follow a record from discovery through verification to
retrieval. Each link opens the tool’s README, or its source where the directory
has no README.

| Directory | What it does |
| --- | --- |
| [`tools/knowledge-mcp`](../tools/knowledge-mcp/README.md) | Serves read-only searches, registry lookups, official source channels and dependency changes over MCP. The Go module also includes an in-process Codex bridge and the MCP 0.1 acceptance tests. |
| [`tools/knowledge-registry`](../tools/knowledge-registry/README.md) | Uses Python and Go to discover components and validate records against JSON schemas. It tracks source acquisition, channel policies, signatures and independent review bundles. Discovery produces candidates for review. |
| [`tools/knowledge-adapter-v2`](../tools/knowledge-adapter-v2/README.md) | Converts accepted acquisition receipts and proposals into a reviewed source bundle for each authority. It runs the snapshot and evidence compilers offline. |
| [`tools/knowledge-snapshot`](../tools/knowledge-snapshot/README.md) | Builds a content-addressed snapshot from a reviewed specification and a local mirror. It also drafts inventories, generates change packs and checks admission. |
| [`tools/knowledge-evidence`](../tools/knowledge-evidence/README.md) | Checks reviewer signatures, the manifest and the raw objects for tampering. It maps each passage to the bytes in the original snapshot. |
| [`tools/knowledge-retrieval`](../tools/knowledge-retrieval/README.md) | Builds a search index and ranks passages with BM25F. Hybrid experiments combine lexical and vector results with reciprocal rank fusion. Evaluation covers multiple domains, reference passages and blind queries. |
| [`tools/knowledge-dogfood-evidence`](../tools/knowledge-dogfood-evidence/README.md) | Collects evidence from a running broker for checks such as citation accuracy, freshness, backup and rollback. A signal it cannot read is recorded as `unavailable` with a reason, never as zero. |
| [`tools/bench`](../tools/bench/sde/README.md) | Grades changes against sde-bench tasks that depend on earlier project decisions. |
| [`tools/docs`](../tools/docs/repo_links.py) | Converts relative links to files outside the published site into repository links during the MkDocs build. |
| [`tools/secrets`](../tools/secrets/gate/main.go) | Scans Git history, including merge commits, with Gitleaks and checks declared HISS-12 exceptions. |

## Where to go next

- [Read the development guide](development.md) to test individual modules.
- [Check the roadmap](roadmap.md) for the status of the separate Helm chart.
