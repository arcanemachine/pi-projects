# pi-agy-bridge integration plan

## Next action

After the user has reloaded Pi, confirm `agy/gemini-4-neon` works from `packages/pi-agy-bridge` with no duplicate provider and no `newer-untested` warning. Then delete the old checkout `/workspace/projects/pi/_git/pi-agy-bridge` (the user approved this; sessions that have not reloaded still run from it).

## Current state

- `packages/pi-agy-bridge` is a submodule of this repository, loaded through root `package.json`. Neither Pi settings file lists it separately.
- It is a fork of `@timmyjl12/pi-agy-bridge`: branch `upstream` is the pristine `0.5.22` import, `main` is the fork. The upstream GitHub repository returns 404, so the import came from the npm tarball, which has no `tests/`.
- `v0.5.23` is the first fork release, tagged locally. Its `CHANGELOG.md` lists the fork's changes.

## Decisions (user)

- Package name: `@arcanemachine/pi-agy-bridge`.
- Versions continue upstream's `0.5.x` numbering, with a `CHANGELOG.md` from the first fork release.
- Remove `_git/pi-agy-bridge` once the submodule is verified.

## User-owned

- Create `git@github.com:arcanemachine/pi-agy-bridge.git` and push `main`, `upstream` and `v0.5.23`. Do this before pushing the superproject, whose submodule pointer needs it.
- Publish to npm if wanted.
