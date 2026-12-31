# Context alarm

Status: interface agreed with the user, not built. Still to come: review of this plan by `neon`, build, review, release.

## Purpose

The agent is told when its context has grown past a level, so that it compacts, or suggests it, before the context gets expensive.
Automatic supercompaction does not cover this: it goes by percentage, and is off in the user's settings.

## Interface (`packages/pi-context-available`)

- `/context alarm`: shows whether it is on, and the level.
- `/context alarm 300`: sets the level to 300k tokens and turns it on.
- `/context alarm on`: turns it on, with the level last set in the session, else the default.
- `/context alarm off`: turns it off and keeps the level.
- With autocomplete.
- A flag that turns it on for one Pi process, so that sub-agents can have it.
- Settings under `pi-context-available`: the level (300k by default) and on or off (off by default). The user wants no entry in their
  own settings. The commands do not write settings; they last for the session, also after `/reload`.

## Behavior

- It goes off once when the context passes the level, and again only after it has been below it.
- While the agent works, it gets the message before its next step. When idle, the message waits for the user's next one and does
  not start a turn.
- The agent and the user see the same line: "Context is at 304k tokens, past the alarm at 300k. Finish the current step, then
  compact if you may, or suggest it to the user."

## To keep in mind

- A similar alarm for the workers of another project is in `/workspace/projects/support/projects/practorium/context-alarm.ts`
  (flags, only for workers, tells a leader). It stays as it is.
- The message is a new one at the end of the conversation, so it costs no prompt cache. It must stay in the context as sent.
- The README says that there is no user command because Pi shows the usage: to be changed.
- Tests, and a run with `scripts/live-pi`.
