# pi-agy-bridge integration plan

## Next action

None for agents: the integration is finished, verified live from `packages/pi-agy-bridge` on `agy` 1.6.4, and the old `_git/pi-agy-bridge` checkout is deleted. What remains is under "User-owned".

## Current state

- `packages/pi-agy-bridge` is a submodule of this repository, loaded through root `package.json`. Neither Pi settings file lists it separately.
- It is a fork of `@timmyjl12/pi-agy-bridge`: branch `upstream` is the pristine `0.5.22` import, `main` is the fork. The upstream GitHub repository returns 404, so the import came from the npm tarball, which has no `tests/`.
- `v0.5.23` is the first fork release, tagged locally. Its `CHANGELOG.md` lists the fork's changes.

## Decisions (user)

- Package name: `@arcanemachine/pi-agy-bridge`.
- Versions continue upstream's `0.5.x` numbering, with a `CHANGELOG.md` from the first fork release.

## User-owned

- Create `git@github.com:arcanemachine/pi-agy-bridge.git` and push `main`, `upstream` and `v0.5.23`. Do this before pushing the superproject, whose submodule pointer needs it.
- Publish to npm if wanted.
