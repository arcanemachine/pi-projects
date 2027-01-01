# pi-handoff

## Next

Nothing is planned. Keep using it on real, long sessions, and fix only what gets in the way.

## Status

`0.6.5` is released: `Escape` stops the agent and keeps the handoff, and only `/handoff cancel` ends it. Usage is in the package `README.md`.

Nine handoffs in a row of Practorium's leader, looked at afterwards:

- From `ready` to the report took 1 to 3 minutes, and the new session then had 45k to 85k tokens of context.
- No lost decision of the user was found. What did go wrong were outdated notes, a wrong port, and preferences that the user had to repeat.
  A new leader also argued against what the one before had learned, which `0.6.4` addresses.
- The old session corrected the new one's reply nearly every time, so that step earns its place. "Not confirmed" never came up.

No handoff with `0.6.4` was among them. Having the new session read or quote the user's own messages was considered and dropped: the
user wants trust, with some checking, not more steps.

## Decisions in force

- The exchange between the two sessions is the feature. The process stays loose and agent-driven; the tool enforces only what must happen, such as the read-back.
- The old session's file never changes after the switch: only a copy is questioned. The copy keeps the session ID, which the prompt cache depends on.
- "Not confirmed" holds up the finish once, never twice.
- The user may go back and let the old session work again. The new session can ask it a question after the handoff, which is allowed but not encouraged: the files and session logs come first.
- No split views, overlays or confirmation before the switch.
- The package is self-contained and knows nothing of other extensions. The old session passes on slash commands instead, such as rejoining the bus.
- The new session gets the same setup and permissions as the old one, unless the user says otherwise.
- The user decides when to hand off: nothing starts one automatically, and an agent can do it only with `--handoff-allow`.
- The guidance has to work for weaker models: check prompt changes on DeepSeek Flash with `scripts/live.mjs`.

## Working on it

Running sessions load `packages/pi-handoff` from the working tree, and read it again at a switch or reload. Build in a worktree, with its own `node_modules`, and run the binaries directly: `pnpm run` reinstalls, through a symlink too.
