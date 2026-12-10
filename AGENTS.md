# Repository Guidelines

## Project Structure & Module Organization

`Quick Notes Kit` is an Electron desktop utility app built with Vue 3 and TypeScript.

- `src/main/`: Electron main-process code, tray behavior, IPC registration, and SQLite-backed services.
- `src/preload/`: typed bridge APIs exposed to the renderer through `contextBridge`.
- `src/renderer/src/`: Vue UI, page shells, shared types, and tool metadata.
- `src/renderer/src/components/tools/`: individual tools such as notes, TOTP, timestamp conversion, and data formatters.
- `src/renderer/src/views/`: page container components.
- `build/`: platform packaging assets (`build/win`, `build/mac`, `build/linux`).
- `resources/`: runtime assets such as tray icons.
- `.github/workflows/release.yml`: tag-triggered CI that builds Windows, macOS, and Linux packages and publishes them to a GitHub Release.
- `dist/` and `out/`: generated output; do not edit or commit generated artifacts.

## Build, Test, and Development Commands

- `pnpm install`: install dependencies.
- `pnpm dev`: start Electron + Vite in development.
- `pnpm start`: preview the built app locally.
- `pnpm format`: format the repository with Prettier.
- `pnpm format:check`: verify formatting without writing changes.
- `pnpm lint`: run ESLint checks.
- `pnpm lint:fix`: auto-fix ESLint issues.
- `pnpm typecheck`: run TypeScript checks for main and renderer code.
- `pnpm build`: type-check and build production bundles.
- `pnpm build:unpack`: package an unpacked application directory.
- `pnpm build:win`: package the Windows installer.
- `pnpm build:mac`: package macOS artifacts.
- `pnpm build:linux`: package Linux artifacts.

Run `pnpm format:check`, `pnpm lint`, and `pnpm build` before opening a PR.

## Coding Style & Naming Conventions

- Use TypeScript for new code and Vue SFCs for renderer pages.
- Use 2-space indentation in `.ts`, `.vue`, `.json`, `.yml`, and `.md`.
- Use `PascalCase` for Vue component filenames, for example `LocalNotesTool.vue`.
- Use `camelCase` for variables, functions, and composable-style helpers.
- Keep Node/Electron access in `src/main/` or `src/preload/`; renderer code should use the typed preload API.
- Register new tools in both `src/renderer/src/data/tools.ts` and the async component map in `App.vue`.
- Format with Prettier and keep ESLint warnings at zero.

## Testing Guidelines

No dedicated test framework is configured yet. Current validation is:

- `pnpm format:check`
- `pnpm lint`
- `pnpm typecheck`
- `pnpm build`

If tests are added, prefer `*.test.ts` and place them near the feature or under `tests/`.

## Release & Versioning

- `package.json` `version` is the single source of truth for the application version.
- Release tags use the `vX.Y.Z` form (for example `v1.0.7`) and must match `package.json`.
- The current published release is `v1.0.7`; update the README download section when a new release is published.
- Pushing a `v*` tag runs `.github/workflows/release.yml`, which builds Windows NSIS, macOS DMG/ZIP, and Linux AppImage/DEB artifacts and publishes them to one GitHub Release.
- CI packages with electron-builder `--publish never`; `softprops/action-gh-release` uploads the artifacts. Do not switch CI to electron-builder publishing, because the generic OSS feed in `electron-builder.yml` is reserved for in-app auto-updates.
- macOS CI artifacts are unsigned, and Linux CI skips snap because `snapcraft` is unavailable on the runner.
- GitHub Releases are for distribution only; the in-app updater still uses the generic OSS feed configured in `electron-builder.yml`.

## Commit & Pull Request Guidelines

Git history in this workspace is not reliable enough to infer a project-specific convention. Use short imperative commit messages such as `Add JSON to PHP array converter`.

PRs should include a concise summary, linked issue or task when available, screenshots for UI changes, and the validation commands you ran.

## Security & Configuration Tips

This app stores notes and TOTP data locally in SQLite under Electron `userData`. Do not commit real secrets, exported backups, or generated databases. Review `electron-builder.yml` carefully before changing icons, installer behavior, maintainer metadata, or application metadata.
