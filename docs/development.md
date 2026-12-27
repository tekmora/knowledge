# Development

Start at the repository root. Read the [contribution guide](../CONTRIBUTING.md)
and choose the checks for the component you changed. The repository check in
[AGENTS.md](../AGENTS.md) is `make verify-all`.

## Go modules

Each module has its own test command. For a first check, try the
[BM25F ranking tests](getting-started.md#try-ranking-without-a-client).

```bash
(cd tools/knowledge-adapter-v2 && go test -v ./...)
(cd tools/knowledge-evidence && go test -v ./...)
(cd tools/knowledge-mcp && go test -v ./...)
(cd tools/knowledge-registry/source-acquisition-plan-enumerator && \
  go test -v ./...)
(cd tools/knowledge-registry/source-acquisition-runner && go test -v ./...)
(cd tools/knowledge-registry/source-acquisition-runner-v3 && go test -v ./...)
(cd tools/knowledge-snapshot && go test -v ./...)
(cd tools/knowledge-retrieval && go test -v \
  -run 'Test(BM25|Dense|Current|Hybrid|Lifecycle|Paired|Situating|FineSpan)' \
  ./...)
```

The MCP module covers the server, bridge and acceptance tests.

### Shared data

Some conformance and integration tests in
[`p1-src03-acquisition-runner`](../tools/knowledge-registry/p1-src03-acquisition-runner/)
and [retrieval](../tools/knowledge-retrieval/) need shared data.
Point `KNOWLEDGE_DATA_ROOT` at a directory containing these paths.

- `knowledge/registry/schemas/`
- `knowledge/registry/acceptance/p1-src-03/`

From the relevant module, run the tests with that directory set.

```bash
KNOWLEDGE_DATA_ROOT=/path/to/data go test ./...
```

If the variable is unset or empty, those tests skip with the prefix
`knowledge data root absent:` followed by the test purpose. If you set it
and a required file is missing, the test fails and reports the path.
Tests that use the [canonical JSON vectors](../testdata/canonical-json/v1/vectors.json)
fail if that file is missing from this repository.

## Python tests

Run the independent suites with pytest.

```bash
# Dogfood evidence checks that fail closed
python3 -m pytest -q tools/knowledge-dogfood-evidence/tests/test_fail_closed.py

# KB-MCP proxy
python3 -m pytest -q apps/ai/kb-mcp/files/test_mcpo_proxy.py
```

`make test` also runs the
[registry tests](../tools/knowledge-registry/tests/) that work in this
repository. Some of the others need the monorepo schemas under
`knowledge/registry/schemas/` and the packages in
[requirements-reviewed.txt](../tools/knowledge-registry/requirements-reviewed.txt).
The [server tool tests](../apps/ai/kb-mcp/files/test_server_tools.py) use the
container dependencies in
[requirements.lock](../apps/ai/kb-mcp/files/requirements.lock).

## Helm chart

To check the [retired chart](roadmap.md#retired-chart) locally, lint it and
render its templates.

```bash
helm lint apps/ai/kb-mcp
helm template kb-mcp apps/ai/kb-mcp > /dev/null
```

## Documentation site

Install the pinned packages in a virtual environment, run the link tests and
build the site. The strict build fails on a broken link.

```bash
python3 -m venv .venv && . .venv/bin/activate
pip install --require-hashes -r docs/requirements.txt
python3 -m unittest discover -s tools/docs
mkdocs build --strict
```

The [Docs site workflow](../.github/workflows/docs.yml) runs the last three
commands on every pull request.

## Public tree check

Keep home paths, private network addresses, former private host names and
the retired product name out of tracked files.

```bash
python3 -m unittest discover -s scripts -p 'test_*.py'
python3 scripts/check_public_tree.py
```

The first command runs planted cases. The second reads every tracked file.
The [address list](../scripts/public-tree-addresses.txt) records example
addresses from upstream fixtures by file. An unused entry fails the check.
The [Public tree check job](../.github/workflows/public-tree.yml) runs both
commands on every pull request.

## Project history and layout

Archeion began as the Cordana knowledge subsystem in a private monorepo
under the same ownership. The extraction kept the original paths at
`origin/main` commit `1b8c489d46868ccf8103a144c250e5534f8d9ecf` on 2026-09-05.
Earlier history remains in the source monorepo.

The [public repository](https://github.com/tekmora/knowledge) contains the
[README](../README.md), [Git ignore rules](../.gitignore) and
[Gitea CI workflow](../.gitea/workflows/ci.yml). The original components
retain these paths.

| Source path | Role |
| --- | --- |
| [`tools/knowledge-registry`](../tools/knowledge-registry/README.md) | Record discovery, validation, snapshots and materialisation, including Git and OCI acquisition |
| [`tools/knowledge-mcp`](../tools/knowledge-mcp/README.md) | Go MCP server and bridge |
| [`tools/knowledge-retrieval`](../tools/knowledge-retrieval/README.md) | Hybrid search engine |
| [`tools/knowledge-snapshot`](../tools/knowledge-snapshot/README.md) | Snapshot compiler and change packs |
| [`tools/knowledge-evidence`](../tools/knowledge-evidence/README.md) | Evidence compiler and review verification |
| [`tools/knowledge-adapter-v2`](../tools/knowledge-adapter-v2/README.md) | Conversion from external sources to canonical records |
| [`tools/knowledge-dogfood-evidence`](../tools/knowledge-dogfood-evidence/README.md) | Operational evidence and admission checks |
| [`apps/ai/kb-mcp`](../apps/ai/kb-mcp/README.md) | Python FastMCP server and Helm chart |
