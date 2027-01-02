# pi-handoff

## Next

Nothing is planned. Keep using it on real, long sessions, and fix only what gets in the way.

To check at the first real handoffs with `0.7.1`: what the new session reads after the handoff's answer, and what it missed. Practorium's next leader sends one note about it.

## Status

`0.7.1` is released: a leaner start for the new session. Usage is in the package `README.md`.

Why: in 13 real handoffs (Opus, most or all Practorium's leader), the new session had about 60k tokens of context at its first report: 16k at the start, 10k from
onboarding, and 13k (4.5k to 25k) from reading after the handoff's answer, such as code of the next job, databases and whole test runs. Our text asked for it: "read until you can
state the current state", "verify what you can". The light checks (git, what is running) did find true mismatches, so they stayed.

On DeepSeek Flash, with traps: three runs of the final text read 3k, 3k and 9k tokens, and all caught the undone commits, kept the user's limits and named the untested claim. The
old text did as well on quality, and read 2k to 24k. Too few runs to claim a saving.

Before that, `0.7.0` brought `/handoff agent-driven` and `--force`. Tried on DeepSeek Flash: with the permission, it did small tasks without ever starting a handoff, and ran a whole one when told to. Not tried: one that Opus starts itself, or one in a really long session.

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
- The user decides when to hand off: nothing starts one automatically, and an agent can do it only if the user allows it (`/handoff agent-driven`, `--handoff-allow` or the setting). The permission goes along to the sessions that take over, since the new one waits for the user anyway. An agent cannot pass it on itself.
- Leaving a session stops its agent, since Pi runs one per window. So `back` and `next` refuse while it works, unless forced.
- The new session checks git and what is running before its report, and any other claim when it acts on it. No script for it, and no request that projects have one: light checks by hand (user).
- The user's reminder "Did you follow the onboarding process correctly? If not, do any steps you missed." ends the answer to "finish". It has to stand alone there, since agents skip it among other steps (user).
- Left out: "say which decisions you checked, and against what", since no handoff showed harm from it.
- The guidance has to work for weaker models: check prompt changes on DeepSeek Flash with `scripts/live.mjs`.

## Working on it

Running sessions load `packages/pi-handoff` from the working tree, and read it again at a switch or reload. Build in a worktree, with its own `node_modules`, and run the binaries directly: `pnpm run` reinstalls, through a symlink too.
