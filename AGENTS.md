# Obsidian Jarvis UI

3D WebGL graph of an Obsidian vault with an Iron Man/Jarvis aesthetic. React 18, TypeScript, Three.js, Vite front end; Express API server.

## Runtime and commands

Bun 1.3+ (`bun install`, `bun run <script>`). The server runs natively under Bun, no tsx; `sharp` (for `@xenova/transformers`) builds via `trustedDependencies`.

- `bun run dev`: API server (`bun --watch server/index.ts`, port 3001, `/api/graph`) plus Vite (port 5173, proxies `/api`).
- `bun run build` (tsc + vite build), `bun run lint`, `bun run test` (vitest, `src/**/__tests__/**/*.test.ts`).
- Playwright specs live in `tests/` (baseURL `http://localhost:5173`): `bunx playwright test <file> --timeout 90000`.
- Vault path: `vaultPath` in `~/.jarvis-config.json` (written by the first-run setup), else `JARVIS_VAULT_PATH` or `VAULT_PATH`.

## Architecture

- `server/index.ts`: Express API; walks the vault recursively (following symlinks), extracts wikilinks, serves graph JSON. `server/graph-worker.ts` and `server/embeddings.ts` do graph build and embeddings.
- `src/App.tsx`: graph state, sidebar, search, filters.
- `src/components/Graph3D.tsx`: Three.js renderer (nodes, edges, bloom, labels).
- `src/components/Settings.tsx`: settings panel (left side).
- `src/workers/force3d.worker.ts`: force-directed layout in a worker; post messages to update positions each frame. Rust/WASM sim source in `wasm/force-sim/`.

## Key patterns

- Node colours come from the `folder` field via `getNodeColor()` in `src/lib/colors.ts`.
- Edge highlights use the `selectedEdgeLinesRef` overlay (cyan, additive blending); base edges never change colour.
- The vault walk needs `entry.isSymbolicLink() && fs.statSync(full).isDirectory()` for the symlinked `research/` folder.
- Settings persist to `localStorage` (spread, nodeSize, zoom-to-node toggle, etc.).

## Playwright validation (mandatory before committing visual changes)

Always restart the dev server first; never trust screenshots from a stale one.

```bash
pkill -f "vite" 2>/dev/null; pkill -f "server/index.ts" 2>/dev/null
sleep 2
bun run dev &
sleep 5  # wait for vite + api server
bunx playwright test <test-file> --timeout 90000
pkill -f "vite" 2>/dev/null; pkill -f "server/index.ts" 2>/dev/null
```

## Commits and versioning (mandatory)

Conventional Commits drive SemVer tags via `tracking/bump-version.sh`: `<type>(<scope>): <description>`.

- `feat` bumps MINOR; `fix`, `docs`, `chore`, `refactor`, `perf`, `test`, `style` bump PATCH; `BREAKING CHANGE` in the footer or `feat!:` bumps MAJOR.
- `feat:` is ONLY for a brand new capability (new shape, new panel). Improving, tuning, redesigning, or polishing an existing feature is `fix:`. Changing how Saturn looks is a fix; adding Saturn for the first time is a feat. When in doubt, use `fix:`: a wrong feat inflates the version and cannot be undone without rewriting history.
- Never use generic messages (`update`, `fix stuff`, `wip`); each commit must be readable on its own.
- After committing, run `bash tracking/bump-version.sh` (`--dry-run` to preview) to tag. Release: `git push origin master && git push origin <tag>`.
- Phases and tasks: `tracking/tracking.md`.

## Wake callback (mandatory on task completion)

When finishing a task, send the wake notification so the orchestrator knows you are done. The command comes from your task prompt. Never skip it.
