# Context alarm

Status: released locally as `pi-context-available` 0.2.0, reviewed by `neon`. Tried in a real Pi with a fake model only.

- The alarm message is added at `turn_end`, so it needs no queue and starts no turn.
- Whether the agent was told is read from the conversation, so it follows `/tree`, a resume and a compaction.
- Accepted: if the level is crossed in the very step that applies a section compaction, one unneeded line can appear.

## Purpose

The agent is told when its context has grown past a level, so that it compacts, or suggests it, before the context gets expensive.
Automatic supercompaction does not cover this: it goes by percentage, and is off in the user's settings.

## Interface (`packages/pi-context-available`)

- `/context alarm`: shows whether it is on, and the level.
- `/context alarm 300`: sets the level to 300k tokens and turns it on.
- `/context alarm on`: turns it on, with the level last set in the session, else the default.
- `/context alarm off`: turns it off and keeps the level.
- With autocomplete.
- Flag `--context-alarm 300`: turns it on at that level for one Pi process, so that sub-agents can have it.
- Setting `"pi-context-available": { "alarm": { "enabled": true, "atTokens": 300000 } }`. Off by default. Without `atTokens`, 300k; an
  invalid value gives a warning, and 300k is used. The user wants no entry in their own settings.
- The command counts before the flag, and the flag before the setting. The commands do not write settings. They last for the session,
  also after `/reload`, but do not come back with a resumed one.

## Behavior

- It goes off once when the context passes the level, and again only after it has been below it.
- While the agent works, it gets the message before its next step. When idle, the message waits for the user's next one and does
  not start a turn.
- The agent and the user see the same line: "Context is at 304k tokens, past the alarm at 300k. Finish the current step, then
  consider compacting or notifying the user."

## To keep in mind

- A similar alarm for the workers of another project is in `/workspace/projects/support/projects/practorium/context-alarm.ts`
  (flags, only for workers, tells a leader). It stays as it is.
- The message is a new one at the end of the conversation, so it costs no prompt cache. It must stay in the context as sent.
- The README says that there is no user command because Pi shows the usage: to be changed.
- Tests, and a run with `scripts/live-pi`.
