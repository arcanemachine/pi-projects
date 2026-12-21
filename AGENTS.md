# Agent Instructions

This is the root agent file for the `pi-projects` superproject.

## Core model (read first)

- This repo is a **superproject with Git submodules** under `packages/`.
- It is **not** a single-repo monorepo for package source control.
- Each package in `packages/*` is independently versioned and should remain independently usable.

## Scope and exploration

- Keep exploration focused. Do not scan the entire repository by default.
- For package work, inspect only:
  - `AGENTS.md` (this file)
  - root `package.json`
  - `.gitmodules`
  - target package directory in `packages/<name>`
- Only read additional files when required by the current task.

## Workflow rules

- Do not convert submodules into normal directories.
- Do not add monorepo/superproject implementation detail into child package docs unless requested.
- Runtime and dev dependencies used by a child package must be declared in that child package.
- Use pnpm from the repo root for workspace validation.
- When adding package-specific dependencies from the superproject, use `pnpm --filter <package-name> add [-D] <dependency>` from the repo root. This updates the child package manifest and the root lockfile while keeping the child package standalone.
- Follow commit instructions from the most specific applicable agent file (for example `packages/<name>/AGENTS.md`). When work is complete, make the required commit(s) before reporting completion.
- Do not push unless explicitly asked.
- For a requested fix or change to an existing child package, the default delivery sequence is: make and validate the change, commit it atomically in the child repository, prepare and tag the package release locally without publishing it, then commit the updated submodule pointer and any integration changes atomically in this superproject. The user owns npm publication; agents must not run `npm publish` or otherwise publish package artifacts. A direct request to make the package change authorizes those commits and local release preparation unless the user explicitly opts out; pushing Git commits still requires explicit authorization.
- The user probably knows what they work on. Don't brainstorm new extension ideas for them, unless prompted to do so.

### Misc workflow guidelines

- For a plain user-facing Pi extension notification, use `ctx.ui.notify(message, type)`. Do not substitute terminal notification protocols, desktop notification commands, or a custom transcript message when the requirement is an ordinary Pi notification.

## Planning and project meta-documents

- Store project plans, design notes, ideas, task lists, and other project/process meta-documents in the superproject under `docs/<project-name>/`, where `<project-name>` matches the project or extension name.
- For an active effort, use `docs/<project-name>/PLAN.md` as its canonical plan when a plan is needed. Add other focused documents in the same directory when useful.
- Keep these planning and meta-documents out of child package repositories. Child repositories should contain implementation, user-facing package documentation, and package-local maintenance instructions—not superproject coordination artifacts.
- Commit any additions or changes to these planning and meta-documents, keeping those commits separate from implementation changes.
- When promoting a TODO item into active planning, move its relevant content into the canonical `PLAN.md` and remove it from the TODO file instead of duplicating it. Delete the TODO file when no items remain. When lifecycle cleanup leaves `docs/<project-name>/` with no planning or meta-document files, remove that directory as well. Commit related artifact additions, promotions, and removals as one coherent planning-document change.
- Treat plan files as working documents: update them as decisions change, and remove them when the plan's closeout instructions say they are no longer needed.

## Package documentation and metadata

When creating or materially updating an extension package:

- Match the current maintained package baseline: source-loaded `src/index.ts`, TypeScript, Vitest, Prettier, `pi.extensions`, optional Pi peer dependencies, `pi-package` discovery metadata, and a complete npm manifest.
- Read `/workspace/projects/pi/_git/pi-package-template/AGENTS.md` and its `package.json` before creating a package. Treat that template as the authoritative Pi resource-manifest and npm-metadata baseline, adapting its resource directories to the package's actual contents without adding unused resource types.
- Before finalizing a new package, assign a focused documentation survey: have a sub-agent inspect several recently maintained sibling extensions and recent documentation edits, report concrete README/AGENTS/changelog/metadata and workflow conventions, then independently verify the findings. Make the new package documentation match the verified current style rather than copying an arbitrary older package.
- Check the package metadata for the scoped package name, `pi-package` keyword, `pi.extensions`, `files`, repository, homepage, bugs, Node engine, `publishConfig.access`, and optional peer dependencies. Add only dependencies the implementation actually imports.
- Put extension settings in Pi's normal global `settings.json` and trusted project `.pi/settings.json` under an exact top-level namespace matching the extension name. Global and project configuration is the standard extension behavior: trusted project fields override corresponding global fields using Pi's normal settings precedence, and omitted project fields inherit global values. Ignore untrusted project settings. A different configuration scope requires an explicitly approved reason; do not silently make a new extension global-only.
- Keep configuration flat-ish inside that namespace. Prefer directly named scalar settings over an additional settings subgroup when the subgroup adds no useful meaning. Use structured values only when the actual configuration calls for them, such as a map of named presets. Document defaults, validation, override behavior, and any deliberately different merge rules.
- Do not invent a second configuration file by default. A package-owned config file requires explicit approval and an intentional source, precedence, and ambiguity contract.
- Keep agent-facing tool schemas flat and put orchestration in validated configuration when that is sufficient; do not infer executable nested-tool access from `getAllTools()` metadata.
- If an extension action is explicitly user-driven, expose it through a user command rather than an agent-callable tool; do not rely on tool-call provenance checks to enforce that boundary.
- Verify package-local `format:check`, `typecheck`, `test`, `build`, and `npm pack --dry-run`, then run the applicable root `pnpm` validation and an isolated live TUI check for user-facing behavior. Do not run the destructive root formatter for focused package work.
- For a new package whose GitHub repository will be created and pushed by the user, initialize the child locally on `main`, configure the intended standard origin, and do not require remote reachability or push. If a user explicitly requires an existing remote before integration, verify that remote instead; never pretend an unverified remote is cloneable.

## Logos and gallery assets

- When an extension has a gallery logo, the asset must be named `logo.jpg`, be exactly 500×500 pixels, and be encoded as JPEG.
- Add the standard centered 250-pixel logo image with descriptive alt text to the package README.
- Reference the raw GitHub asset in `package.json` → `pi.image` and include `logo.jpg` in the published `files` list.
- Offer logo/gallery artwork and npm release preparation as standard closeout items for new public packages. Under the project convention, an npm release requires an accepted logo. The user owns GitHub repository creation, pushes, and npm publication; agents may perform local commits, tags, packing, and release preparation but must not push or publish without explicit authorization.

## Release and commit order (critical)

When an existing child package changes:

1. Make and validate the focused change.
2. Commit the change atomically in the child package repository.
3. Prepare and tag the package release locally; do not publish it to npm.
4. Commit the updated submodule pointer and any integration changes atomically in the superproject.

For a new package that cannot yet be released, commit the child repository before committing its submodule pointer in the superproject.

## New package workflow

When adding a new extension package:

1. For the standard user-owned GitHub flow, initialize the child locally on `main`, configure its intended origin, and do not probe remote reachability or push. If an existing remote is explicitly required, verify it before using it as a submodule; otherwise record any follow-up needed before external cloning works.
2. Read and follow `/workspace/projects/pi/_git/pi-package-template/AGENTS.md` and `package.json`, then ensure child package basics are complete (`package.json`, `pi` manifest, entrypoint, deps) and match the current package metadata checklist and logo rules when applicable.
3. Run the focused documentation survey described above, independently verify its findings, and bring the package README, AGENTS, changelog, and metadata into the verified current house style.
4. Add the package extension path to root `package.json` → `pi.extensions` for single-install workflow.
5. Update root docs only as needed (`README.md` package list); keep plans, ideas, task lists, and other coordination artifacts in superproject `docs/<project-name>/`, not in the child package.
6. Validate package-local behavior and packaging, then run the applicable root `pnpm` checks and isolated live user-facing verification. Never use the destructive root formatter for focused work.
7. Ask the closeout npm-release and logo questions. Do not publish or push without explicit authorization.
8. Commit the child repository first, then commit the updated superproject pointer and integration changes.

## Formatting discipline

The root formatter (`pnpm run format`) rewrites every package (`packages/*/src/**` and `packages/*/*.md`). It is a destructive, superproject-wide operation.

- For work limited to one package, do **not** run the root formatter. It would rewrite unrelated sibling packages and mix their changes into your task. Use that package's own non-mutating `npm run format:check`, or format only the paths you changed inside that package, for example `npx prettier --write packages/<pkg>/src/ui/flow.ts`.
- Treat superproject-wide formatting as a separate, explicitly approved maintenance task: keep it in a standalone commit without behavioral changes, verify it is formatting-only by inspecting the full diff, using `git diff --ignore-all-space` only as a noise-reduction aid (not proof — line wrapping and import reflow still appear in it), reviewing remaining changes manually, running `git diff --check`, and running typecheck and tests.

## Common commands

```bash
git submodule update --init --recursive
pnpm install
pnpm run build
pnpm run typecheck
pnpm run test
```

## Test-runner capture quirk

Vitest invocations intermittently return completely empty captured output (no `Test Files` line, no `END`) despite exiting `0` with passing tests — a harness/pipe capture artifact, not a test failure. Run a single package's tests with file redirection and a sentinel so an empty capture is obvious:

```bash
cd /workspace/projects/pi/packages/<pkg> && echo BEFORE; node node_modules/vitest/vitest.mjs run --reporter=default > /tmp/v.log 2>&1; echo "rc=$?"; tail -6 /tmp/v.log
```

Do not clear vitest processes with `pkill -f` in the same shell invocation as the test command: the shell's own command line contains the test command (including `vitest`), so `pkill` can match and kill that shell before tests start. The bracketed `[v]itest` pattern only prevents `pkill` from matching its own command line, not the parent shell. If a stale process must be cleared, run that as a separate command using a known PID (`kill <pid>`). Run `pnpm --filter <package-name>` from the superproject root `/workspace/projects/pi`, not from inside the package.
