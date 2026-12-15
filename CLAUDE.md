# Sigfox MCP

An MCP server (stdio transport) that wraps the Sigfox cloud API (`https://api.sigfox.com/v2`) and exposes endpoints as tools. Auth is HTTP Basic with a Sigfox API login/password (CLI flags `--login`/`--password` or env vars `SIGFOX_LOGIN`/`SIGFOX_PASSWORD`).

## Commands

- `pnpm build` — `tsc` typecheck + emit to `dist/`. Use this to verify a change compiles.
- `pnpm dev` — `tsx --watch src/index.ts` for local iteration with credentials in env.
- `pnpm build:mcpb` — produce the distributable `.mcpb` bundle via [scripts/build-mcpb.ts](scripts/build-mcpb.ts).
- `pnpm pack` — build the npm tarball (`prepack` wipes `dist/` and re-runs `tsc` first). Use this to check what would be published.
- No test suite exists. Manual verification via an MCP client is the bar.
- `npm` commands fail inside this repo with `EBADDEVENGINES` (`devEngines` pins pnpm). Use `pnpm`, or `corepack pnpm` if the `pnpm` shim is not set up.

## Distribution and releasing

The server ships two ways from the same `tsc` output: as the npm package `sigfox-mcp` (run with `npx -y sigfox-mcp`; `bin` points at `dist/index.js`, and only `dist/` is published) and as an MCPB bundle for Claude Desktop.

Releases are automated by [.github/workflows/release.yml](.github/workflows/release.yml). To release:

1. Bump the version in **both** [package.json](package.json) and [manifest.json](manifest.json). The server reads its own version from `package.json` at runtime, so nothing in `src/` needs editing.
2. If tools were added or removed, update the `tools` list in [manifest.json](manifest.json).
3. Merge to `main`.
4. Tag that commit on `main` as `v<version>` and push the tag. The workflow then:
   - fails unless the tag, `package.json` and `manifest.json` versions all match and the tagged commit is on `main`;
   - packs with `pnpm pack` and publishes the tarball with `npm publish --provenance` via npm trusted publishing (OIDC; no npm token secret). It runs npm outside the repo because `devEngines` makes npm fail inside it;
   - runs `pnpm build:mcpb` and creates a GitHub Release for the tag with the `.mcpb` attached.

   Each publish step is skipped if already done (version already on npm, Release already exists), so re-running the workflow is safe.

A published npm version can never be overwritten: verify before tagging. To check the package locally, run `pnpm pack`, then start the tarball under the MCP Inspector from the same directory: `pnpm dlx @modelcontextprotocol/inspector@2.0.0 --web npx -y ./sigfox-mcp-<version>.tgz -e SIGFOX_LOGIN=$SIGFOX_LOGIN -e SIGFOX_PASSWORD=$SIGFOX_PASSWORD`.

The npm side needs a one-time setup: on npmjs.com, under the `sigfox-mcp` package's settings, add a trusted publisher for GitHub Actions with repository `nightswinger/sigfox-mcp` and workflow `release.yml`. Version 1.3.0 was published by hand before this workflow existed.

## Architecture

Three layers, kept separate by design:

1. **Client** ([src/client/](src/client/)) — `SigfoxAPIClient` in [client.ts](src/client/client.ts) owns HTTP. Private `request<T>(path, queryParams)` builds the URL, attaches the Basic auth header, parses JSON, and throws on non-2xx. One method per Sigfox endpoint. Types in [types.ts](src/client/types.ts) mirror the API response shapes (timestamps stay as numeric epoch ms here — do not convert at this layer).
2. **Tools** ([src/tools/sigfox/](src/tools/sigfox/)) — one file per tool. Each tool defines `inputSchema` / `outputSchema` (zod), `toolConfig`, and a `callback` that calls a client method and shapes the response. Built with `createTool()` from [factory.ts](src/tools/factory.ts).
3. **Server** ([src/index.ts](src/index.ts)) — registers every tool from the `tools` array in [src/tools/index.ts](src/tools/index.ts) onto an `McpServer` connected via `StdioServerTransport`. Startup logs go to **stderr** (stdout is reserved for the MCP protocol).

The OpenAPI spec at [docs/openapi.json](docs/openapi.json) is the source of truth for endpoint shapes, parameters, and field semantics — consult it when adding or modifying tools.

## Conventions

- **Tool naming:** `sigfox-<verb>-<noun>`. Use `list-` for collection endpoints, `get-` for single-resource endpoints (see existing tools).
- **Timestamps:** the API returns epoch ms as integers. Keep them numeric in client types; convert to ISO 8601 strings in the tool layer via `new Date(value).toISOString()` (mirror [get-device.ts:58-61](src/tools/sigfox/get-device.ts#L58)).
- **Callback return shape:** every tool returns `{ structuredContent: result, content: [{ type: 'text', text: JSON.stringify(result, null, 2) }] }`. Both fields hold the same payload.
- **Query param construction:** in client methods, build a `Record<string, string>` and only set keys whose options are defined — gate optional booleans with `!== undefined` and stringify with `String(...)` (see [client.ts:89-103](src/client/client.ts#L89)).
- **`deep` defaults:** for list endpoints that accept `deep`, default to `true` in the client so nested refs come back unless the caller opts out.
- **Zod descriptions:** every schema field gets a `.describe(...)` — these are surfaced to the LLM as input/output documentation. Include enum value meanings (e.g. `state: 0=OK, 1=DEAD, ...`) where the API uses integer codes.

## Adding a new tool (checklist)

1. Look up the endpoint in [docs/openapi.json](docs/openapi.json) for parameters and response schema.
2. Add request options + response types to [src/client/types.ts](src/client/types.ts). Reuse `Paging` for paginated responses.
3. Add a client method to [src/client/client.ts](src/client/client.ts) following the `Record<string, string>` query-param pattern.
4. Create a tool file in [src/tools/sigfox/](src/tools/sigfox/) modeled on an existing one (`list-*` mirrors [list-device-types.ts](src/tools/sigfox/list-device-types.ts); single-resource `get-*` mirrors [get-device.ts](src/tools/sigfox/get-device.ts)).
5. Register the tool in the `tools` array in [src/tools/index.ts](src/tools/index.ts).
6. Add a row to the tools table in [README.md](README.md) and an entry to the `tools` list in [manifest.json](manifest.json).
7. Run `pnpm build` to typecheck.

## Imports

- ESM with `.js` extensions in import specifiers (TypeScript-style). The package is `"type": "module"`.
- Prefer `import type` for type-only imports — the existing files do this consistently.
