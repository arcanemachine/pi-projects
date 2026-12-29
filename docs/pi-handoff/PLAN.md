# pi-handoff

## Next

Keep using it on real, long sessions, and fix only what gets in the way. The first real handoff (`practorium-leader`, 2026-12-28) worked: one request, one reply, finish, and the bus name carried over. The old session corrected the new one on two points.

Still to check, on real handoffs with `0.4.0`:

- whether anything important was missed, which only shows up later
- whether "Not confirmed" comes up, and is right when it does

Seen once, harmless: the inter-agent "Connected to inter-agent message bus" line reached the new session a second time, as a user message during onboarding.

## Status

`0.4.0` is released: the old session is questioned through a copy, the read-back gets a verdict, prompts and steps show as single lines, `/handoff back` and `/handoff next` go between the sessions, and `/handoff` completes its arguments. Usage is in the package `README.md`.

## Decisions in force

- The exchange between the two sessions is the feature. The process stays loose and agent-driven; the tool enforces only what must happen, such as the read-back.
- The old session's file never changes after the switch: only a copy is questioned. The copy keeps the session ID, which the prompt cache depends on.
- "Not confirmed" holds up the finish once, never twice.
- The user may go back and let the old session work again. The new session can ask it a question after the handoff, which is allowed but not encouraged: the files and session logs come first.
- No split views, overlays or confirmation before the switch.
- The package is self-contained and knows nothing of other extensions. The old session passes on slash commands instead, such as rejoining the bus.
- The new session gets the same setup and permissions as the old one, unless the user says otherwise.
- An agent can start a handoff itself only with `--handoff-allow`.
- The guidance has to work for weaker models: check prompt changes on DeepSeek Flash with `scripts/live.mjs`.

## Ideas, not planned

- Start a handoff automatically at a context threshold.

## Working on it

Running sessions load `packages/pi-handoff` from the working tree, and read it again at a switch or reload. Build in a worktree, with its own `node_modules`, and run the binaries directly: `pnpm run` reinstalls, through a symlink too.
