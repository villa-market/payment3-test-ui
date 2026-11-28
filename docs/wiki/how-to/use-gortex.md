# Navigate with the Villa-only Gortex graph

Gortex is the standard graph tool for code navigation in Villa repositories. It is not an app dependency or a requirement for the offline docs checks.

1. Use your approved Villa Gortex installation. See the [upstream install guide](https://github.com/zzet/gortex/blob/v0.64.11/docs/installation.md) for binary provenance. Use the approved Villa launcher, exposed as `gortex-villa` on your local path, to talk to the Villa-only daemon on its Unix socket. The managed Villa profile uses `$HOME/.local/state/gortex-villa/gortex.sock`. The example intentionally does not use plain `gortex`, which can resolve to an unrelated graph.
2. Before querying, confirm the local socket and the Villa graph with `test -S "$HOME/.local/state/gortex-villa/gortex.sock"` and `gortex-villa daemon status`. If the launcher, socket, or repository index is missing, ask the graph owner. Do not start a generic daemon or index outside the approved Villa roots. No TCP endpoint, web UI, telemetry, or provider API key is required.
3. To use an MCP client, merge the entry in the [stdio proxy example](../../examples/gortex.mcp.json) into your local client configuration. For Claude Code, the repository-local file is `.mcp.json`, which is ignored. Do not overwrite other entries. Reopen the client from the repository root. The example connects to the existing daemon and exposes navigation tools only.
4. Run `gortex-villa query stats --index .` from an approved indexed clone. Search for the redirect and payment-form actions, then confirm findings in [index.html](../../../index.html). If this checkout is not indexed, use Git and targeted file reads. Do not index personal files, credential files, captures, or payment data.

The [wiki](../index.md), not the graph, is the durable repository knowledge base.
