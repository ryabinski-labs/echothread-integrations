# EchoThread integrations

Open-source connectors for [EchoThread](https://echothread.io), the comment system for blogs and docs.

| Package | What it is |
|---|---|
| [`@echothread/mcp`](packages/mcp) | An MCP server: read and moderate your comments from Claude, ChatGPT or any MCP client. |
| [`@echothread/n8n-nodes-echothread`](packages/n8n-nodes-echothread) | n8n nodes: a New Comment trigger and Approve, Reject, Mark Spam and Reply actions. |

Both talk to the [EchoThread public API](https://echothread.io/docs/api) with an API token you create at
[echothread.io/api-tokens](https://echothread.io/api-tokens). A token only ever does what its scopes allow.

## Releasing

- `mcp-vX.Y.Z` (matching `packages/mcp/package.json`): CI tests, publishes to npm with provenance, and publishes to
  the [MCP Registry](https://registry.modelcontextprotocol.io) as `io.echothread/mcp`.
- `n8n-vX.Y.Z` (matching `packages/n8n-nodes-echothread/package.json`): CI tests and publishes to npm with provenance.

MIT licensed.

## Dependency security

CI runs `npm audit --omit=dev --audit-level=high` for the packages users install, and
`npm audit --audit-level=critical` for the development tree. Dependabot watches npm and GitHub Actions.

The root `overrides` in `package.json` keep transitive packages on patched releases:

- `form-data` and `lodash` for `n8n-workflow`, which exact-pins old versions in every 1.x release.
- `zod` 4 for the MCP SDK, which is what `@echothread/mcp` ships.
- `zod` 3.25.76 for `n8n-workflow`. It is a dev/peer dependency (n8n supplies the real copy at
  runtime) and its code needs the zod 3 API; zod 4 breaks it at startup. The zod advisory
  GHSA-mrhx-c7xc-m3w5 has no patched 3.x, so `npm audit` reports it as a dev-only high. It is not
  part of either published package. `zod` 4 for the n8n tree is not an option: `n8n-workflow` 3.x
  still requires zod 3, and zod 4 crashes it at startup (`z.string().ip` and the old
  `discriminatedUnion` shape were removed).

`npm ls` marks the n8n overrides "invalid" because they do not satisfy the upstream exact pins. Drop
an override once the upstream package depends on a fixed version by itself.
