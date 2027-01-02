# Agent Instructions

Workspace facts for the `pi-projects` superproject at `/workspace/projects/pi`.

- The root repository is a Git superproject tracking independently versioned packages under `packages/*` as submodules (`main` branches, GitHub `arcanemachine/*` remotes). It is not a monorepo for package source control.
- Root `package.json` lists all package entrypoints in `pi.extensions` for single-install loading; packages remain independently installable. Workspace tooling and the lockfile live at the root and use pnpm.
- Package-local dependencies are declared in each child package manifest; `pnpm --filter <package-name> ...` from the root updates that manifest and the root lockfile together.
- The package template is at `_git/pi-package-template/`.
- READMEs follow `docs/readme-guide.md`, and `docs/readme-rewrite.md` says how to rewrite them.
- Superproject planning and coordination documents live in `plans/<project-name>/`, and those about the whole project in `plans/_meta/`; child package repositories contain implementation and package documentation only.
- `pnpm run format` at the root rewrites `packages/*/src/**/*.ts` and `packages/*/*.md` across every package except `pi-agy-bridge`, a fork whose upstream code must not be reformatted.
- Package release commits and tags live in each child repository; the superproject tracks each package by submodule commit. When work that changes what a package ships is finished and verified, cut its release as the last step, without asking: version bump, changelog, commit, local tag, submodule pointer. GitHub repository creation, pushes, and npm publication are user-owned: the user runs `scripts/sync-all` on the host, which needs the version tag on the latest commit.
- When something is ready to sync, give the user the command with only the packages that changed, such as `scripts/sync-all pi-retry pi-stash`. Without names it checks every package, which takes much longer.
- After a publish, npm can show the old version for minutes, even with 404s for the new one. You can check, but don't wait for it or treat it as a problem.

## Changing an extension

For a new feature, or a change that the user will notice:

1. **Idea:** look at the code, then propose the interface to the user: commands, settings, and the exact texts. Build once they agree.
2. **Plan:** have a `reviewer` sub-agent check a short plan: purpose, changes, what is left out, how it will be tested, what is unsure.
3. **Build:** write it with tests, and try it in a real Pi.
4. **Review:** the same reviewer checks the result, then the fixes for what it found. Check each point yourself: fix it, or decline it with the reason. If you still disagree after three rounds, ask the user.
5. **Finish:** cut the release, then show the user what changed and how to try it.

Use a new reviewer for each piece of work. Go back to the user in between only if a review would change what they agreed to. A small fix needs only steps 3 to 5.

## Which message to use

- **Reply to a command, or a short notice:** `ctx.ui.notify`. Only the user sees it, and it isn't saved.
- **Lasting row in the chat, for the user only:** `pi.appendEntry` with `pi.registerEntryRenderer`. The model never gets it.
- **For the agent:** `pi.sendMessage`. The model always gets it. `display` only decides whether the chat shows it too, and `/tree` lists it either way.
- **Ongoing state:** `ctx.ui.setStatus` (footer) or `ctx.ui.setWidget` (above the input).
  - A footer status ends with an emoji and a space, which set it apart from the next one: `Handoff: Taking over... 🤝 `. Each extension has its own emoji. Leave out commands that the user knows anyway.

What the user reads starts with a capital letter, also after a label (`Handoff: Taking over...`), except for names and commands. Something in progress that ends by itself has trailing dots (`...`).

Details, such as when a message is delivered and whether it starts a turn: `docs/extensions.md` in the installed Pi package.

## Testing

- Check what the user sees, or reproduce a bug that needs the real interactive Pi, with `scripts/live-pi` (`-h`); it can also compare old and new code. When Pi's SDK or `--mode rpc` can cover it, write a permanent test instead.
- `scripts/check-cache [session.jsonl]` (`-h`) shows which model calls missed the prompt cache and why, for any Pi session. Sub-agents that `pi-subagent` started from it are included; to check one alone, give its file from `~/.pi/agent/sessions/subagents/`.
  - Run it after a real test of anything that makes model calls, starts sub-agents or changes what the model sees, and when the user reports a cache miss.
  - Test with a session that was also reloaded and compacted: short, fresh ones hide such problems, and in a long one a single miss is expensive.

## Tooling quirks

- Vitest can exit 0 with passing tests while captured stdout is empty (a harness/pipe capture artifact).
- Running `pkill -f` in a shell invocation whose command line also contains a `vitest` command can kill that shell.
