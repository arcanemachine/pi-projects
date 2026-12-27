# pi-agy-bridge integration plan

## Next action

Next session: integrate `pi-agy-bridge` into `/workspace/projects/pi` as the `packages/pi-agy-bridge` submodule using remote `git@github.com:arcanemachine/pi-agy-bridge.git`. The parent owns scoping, review, and validation; a `worker` subagent does the mechanical integration.

## Current verified facts

- Source repository: `/workspace/projects/pi/_git/pi-agy-bridge`, unpacked from `@timmyjl12/pi-agy-bridge@0.5.22`.
- Git state: `upstream` branch is the pristine `0.5.22` import; `main` carries local fixes, the `agy 1.6.4` compatibility baseline, and a rewritten README. No `origin` remote is configured yet.
- Remote to add: `git@github.com:arcanemachine/pi-agy-bridge.git`. Repository creation and pushes are user-owned.
- Pi currently loads it directly from `/workspace/projects/pi/_git/pi-agy-bridge` in `/workspace/.pi/agent/settings.json` and `settings.example.json`. It is not yet in `/workspace/projects/pi/packages`, `.gitmodules`, root `package.json` `pi.extensions`, or the root `README.md` package list.
- Local `pi-agy-bridge` behavior is verified live on `agy 1.6.4` with `agy/gemini-4-neon`: native tool calls work without MCP polling indirection, cache hits are ~99% across turns, zero-usage intermediate records are absent after reload, and the free `compat:probe` exits `0` (`identical`). The `agy 1.6.4` baseline was recorded after confirming the only probe change is removal of the unused `auto` session mode.
- Local fixes on `main`: headless Linux OAuth token symlinking with atomic relink/cleanup (never reading or copying token contents), separate-process `pi-subagent` child registration, unconditional blocking of agy's internal orchestration tools, headless auth in `compat:probe`, and the rewritten README. `typecheck` passes.
- `pi-subagent` v1.12.0 is released locally (tagged, superproject pointer updated) with the `claude-bridge` fork prompt-cache fix.

## Integration steps (next session)

1. Worker configures the local `pi-agy-bridge` `origin` remote to `git@github.com:arcanemachine/pi-agy-bridge.git` and keeps both `upstream` and `main` ready for the user to push.
2. Worker moves/integrates the repository at `/workspace/projects/pi/packages/pi-agy-bridge` as a submodule:
   - add the `.gitmodules` entry for `packages/pi-agy-bridge` with the remote URL;
   - add `./packages/pi-agy-bridge/src/index.ts` to root `package.json` `pi.extensions`;
   - add the package to the public package list in root `README.md`;
   - remove the direct `/workspace/projects/pi/_git/pi-agy-bridge` entry from `/workspace/.pi/agent/settings.json` and `settings.example.json` (the root `/workspace/projects/pi` entry will load it through root `package.json`);
   - update and commit the superproject pointer.
3. Parent reviews the integration diff, runs `tsc --noEmit` / `compat/probe-cli.ts` / root checks as appropriate, and verifies Pi loads `agy/gemini-4-neon` once with no duplicate provider.
4. Resolve fork release metadata before tagging/publishing: the package still reports `0.5.22` and the upstream tarball has no `CHANGELOG.md`; decide the fork version/changelog convention before creating a local release tag or publishing.
5. User-owned follow-ups: create/push the GitHub repository and publish to npm if desired.

## Open questions

- What version/changelog convention should the fork use (continue upstream versioning vs. fork-specific version)? Pick continuing upstream `0.5.x` numbering unless the user wants a fork-specific release scheme.
- Package name for this fork/npm publication: keep `@timmyjl12/pi-agy-bridge`, or rename to `@arcanemachine/pi-agy-bridge`. Pick `@arcanemachine/pi-agy-bridge` if publishing under the user's scope.
- Remove `/workspace/projects/pi/_git/pi-agy-bridge` after moving the repository into `packages/pi-agy-bridge`? Pick removing the stale duplicate once the submodule is verified.
