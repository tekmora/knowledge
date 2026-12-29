<div align="center">

# Archeion

Archeion is for people who run coding agents.
It traces an agent’s answer to the file, line and hash behind it.

[![Release: none yet](https://img.shields.io/badge/release-none_yet-94a3b8?style=for-the-badge&labelColor=111a35)](https://github.com/tekmora/knowledge/releases)
[![public tree](https://img.shields.io/github/actions/workflow/status/tekmora/knowledge/public-tree.yml?branch=main&label=public%20tree&style=for-the-badge&labelColor=111a35)](https://github.com/tekmora/knowledge/actions/workflows/public-tree.yml)
[![Licence: EUPL-1.2](https://img.shields.io/badge/licence-EUPL--1.2-3b82f6?style=for-the-badge&labelColor=111a35)](LICENSE)

<picture>
  <source media="(max-width: 600px)" srcset="docs/assets/brand/readme-phone.png">
  <img src="docs/assets/brand/readme.png" alt="Archeion’s archive of scrolls and a seal press">
</picture>

[Documentation](https://tekmora.github.io/knowledge/) ·
[Get started](https://tekmora.github.io/knowledge/getting-started/) ·
[Tools](https://tekmora.github.io/knowledge/tools/) ·
[Contribute](CONTRIBUTING.md)

</div>

It is a knowledge registry, a search engine and an MCP server.
The search covers [selected files](docs/getting-started.md#what-the-search-covers),
mostly documentation, configuration and scripts. It isn’t a full code search.

> **Status** — Build from source to search a Git worktree over MCP today.
> The Go modules and Python scripts live under [tools/](tools/).
> There’s no tagged release yet.

## Why

When an agent cites a rule, you can open the exact lines it read.
The hash lets you check whether the file has changed since indexing.
You can search a local worktree before you set up a registry.

## Start

You need Go 1.26 or later and Git at `/usr/bin/git`.
That path must be the program itself: no symbolic link there or in `/usr` and
`/usr/bin`.
The server doesn’t build on native Windows.
Replace the last path with your Git worktree.

```bash
git clone https://github.com/tekmora/knowledge && cd knowledge/tools/knowledge-mcp
go build -o archeion-knowledge-mcp .
./archeion-knowledge-mcp -repository-root /path/to/your/repository
```

The read-only server waits for MCP requests on standard input.
To let your client start it over stdio, use absolute paths in its server entry.

```json
{
  "command": "/path/to/archeion-knowledge-mcp",
  "args": ["-repository-root", "/path/to/your/repository"]
}
```

Call `registry_status` with `{}`. Without a registry, you’ll see this field.

```text
"state":"not_configured"
```

You can still use `knowledge_search`, `knowledge_get` and `knowledge_context`.
Check index coverage with `knowledge_status`. A registry supplied by hand always
reports `partial`. Full authority requires a verified signed generation.

To try the search engine without a client, run the ranking tests from the
checkout root. The [test prerequisites](docs/getting-started.md#try-ranking-without-a-client)
include a trusted `ssh-keygen`. Look for `ok` in the output.

```bash
cd tools/knowledge-retrieval && go test -run TestBM25F ./...
```

## How it works

```mermaid
%%{init: {'theme': 'base', 'themeVariables': {'fontFamily': 'ui-sans-serif, Segoe UI, Helvetica, Arial, sans-serif', 'fontSize': '15px', 'primaryColor': '#111a35', 'primaryTextColor': '#e2e8f0', 'primaryBorderColor': '#3b82f6', 'lineColor': '#3b82f6', 'edgeLabelBackground': '#111a35', 'tertiaryColor': '#0b1020'}}}%%
flowchart TD
    g["Git worktree"]:::input --> idx["Index selected<br/>tracked files"]:::step
    idx --> search["Rank matching<br/>passages"]:::step
    query["Agent query<br/>over MCP"]:::input --> search
    search --> cite["File, lines<br/>and hash"]:::decide
    classDef input fill:#0b1020,stroke:#06b6d4,stroke-width:2px,color:#e2e8f0
    classDef step fill:#111a35,stroke:#3b82f6,stroke-width:2px,color:#e2e8f0
    classDef decide fill:#111a35,stroke:#8b5cf6,stroke-width:2px,color:#e2e8f0
```

## Documentation

| Page | What it answers |
| --- | --- |
| [Get started](https://tekmora.github.io/knowledge/getting-started/) | How do I check my first search result? |
| [Tools](https://tekmora.github.io/knowledge/tools/) | Which tool builds or verifies each record? |
| [Development](https://tekmora.github.io/knowledge/development/) | How do I test a change locally? |
| [Roadmap](https://tekmora.github.io/knowledge/roadmap/) | What works today and what’s planned? |

## The name

Archeion (say *ar-KAY-on*) is Greek for the house of records. The *arkheion*
was a Greek city’s public records office, where it kept official records and
evidence.

Archeion is a Tekmora project. Tekmora (say *TEK-mo-ra*) comes from the
Homeric Greek *tekmor*, a set goal and the sign that shows the way to it.

## Contribute

Read [CONTRIBUTING.md](CONTRIBUTING.md) and the
[development guide](docs/development.md). Run `make verify-all` before
submitting a change, as described in [AGENTS.md](AGENTS.md).

## Licence

The [European Union Public Licence, version 1.2](LICENSE) covers the code
today and will apply to the first release and all later releases.

| Part | Licence |
| --- | --- |
| Original code, configuration and test data | `EUPL-1.2` |
| This README and the documentation text in `docs/` | `CC-BY-SA-4.0` |
| Fonts in [docs/assets/fonts/](docs/assets/fonts/) | `OFL-1.1` |
| Upstream files and excerpts in the scorer-blind fixtures in [tools/knowledge-retrieval/testdata/](tools/knowledge-retrieval/testdata/) | `BSD-3-Clause` (Go), `Apache-2.0` (Kubernetes and Cilium) |

[REUSE.toml](REUSE.toml) lists the 2026 copyright notices, other copyright
holders and licences by path. [LICENSES/](LICENSES/) holds the licence texts.
The [REUSE lint job](.github/workflows/licence.yml) checks each pull request.
Run `reuse lint` for the same check locally.

## Governance

[![Standards: HISS adopted](https://img.shields.io/badge/standards-HISS_adopted-06b6d4?style=for-the-badge&labelColor=111a35)](AGENTS.md)

<!-- praetor:readme-governance:start -->
Praetor manages this repository's declared governance policy. This managed
block records adoption state; it is not a verification certificate.

**Verification**: `make verify-all` runs the repository's configured
verification cascade.

**HISS Audit**: `praetorctl audit` enforces policy, generated-surface
integrity, and the debt ratchet.

**Context Sync**: `praetorctl compile-context --verify` verifies every
generated agent context against `AGENTS.md`.

**Debt Baseline**: `.standards-baseline.json` anchors the debt ratchet at
527 recorded infractions; audit forbids growth.
<!-- praetor:readme-governance:end -->
