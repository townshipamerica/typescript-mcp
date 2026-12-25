# townshipamerica-mcp (TypeScript)

MCP server (stdio) for PLSS and Texas TXSS tools, published to npm as `townshipamerica-mcp`. It calls the Township America API (`https://developer.townshipamerica.com`). Requires Node.js 22+. Tools, environment variables and quota are in `README.md`.

## Commands

```bash
npm ci
npm run build      # tsup, to dist/
npm run dev        # tsup --watch
npm test           # vitest run
npm run typecheck  # tsc --noEmit
```

No lint is configured.

## Verification

Run `npm run typecheck`, `npm test` and `npm run build`. The only workflow is publish, so no CI runs on pull requests, and it does not type check.

## Release

Pushing a `v*` tag runs `.github/workflows/publish.yml`: `npm ci`, build, test, a check that the tag matches the `version` in `package.json`, then `npm publish --access public` (secret `NPM_TOKEN`).

## Gotchas

- `PACKAGE_VERSION` in `src/constants.ts` (server version and `User-Agent`) is separate from `package.json`, and the tag check does not cover it.
- Constants in `src/constants.ts` are marked as aligned with the sibling `python-mcp` repo (file header).
- `TA_API_KEY` is a legacy alias for `TOWNSHIP_AMERICA_API_KEY` (`README.md`).

## Docs map

- `RELEASE.md`: registry submission checklist. Its paths and publish steps predate this repo's layout; use `publish.yml` to release.
