# Context alarms

Status: released as `pi-context-available` 0.3.0. Nothing is planned. 0.2.0 had one alarm with a fixed text.

## Purpose

The agent is told when its context has grown past a level, so that it compacts, or suggests it, before the context gets expensive.
Automatic supercompaction does not cover this: it goes by percentage, and is off in the user's settings.

The user wants several alarms with their own instructions: a less serious one ("do a super compaction soon") and a serious one
("wrap up what you're doing right now"). They want to set and remove them, with better autocomplete, and a text that does not read
awkwardly. How serious an alarm is, its instructions say; there is no setting for it.

## Interface (agreed with the user)

An alarm is a level, in thousands of tokens, and optional instructions. Each level has one alarm.

- `/context alarm`: shows the alarms.
- `/context alarm off [level]`: turns all alarms off, or only that one, and keeps them. `on [level]` turns them on again.
- `/context alarm remove <level>|all`
- `/context alarm set <level> [instructions]`: adds or changes one, and turns it on.
- The commands only change the current session, also after `/reload`. They do not write settings.
- Setting: `"pi-context-available": { "alarms": [{ "atTokens": 200000, "instructions": "Super compact soon." }] }`. None by default.
  With `"enabled": false`, an alarm starts turned off in each session.
- Flag for one Pi process: `--context-alarm "300 Wrap up."`. It replaces the alarms from the settings.
- Gone: `/context alarm 300`, the setting `alarm`, the default level. The user wants people to manage their own alarms.

What the agent and the user see:

- With instructions: `Context is at 203k tokens. The user's instructions for 200k: Super compact soon.`
- Without: `Context is at 304k tokens, past the alarm at 300k.` No advice that the user did not write.

Every command answers with the list:

```
Context alarms:
  200k (off): Super compact soon.
  300k
```

or `Context alarms: None`.

Autocomplete, one step at a time:

- `alarm`, then `off`, `on`, `remove` and `set`, then the level. `off` lists the alarms that are on, `on` those that are off. A choice that needs more ends with a space, so that typing can go on at once. Pi opens
  the next menu only at the first letter or digit.
- `remove` lists the alarms, with the instructions as the description, and `all` if there are several.
- `set` lists them too. Picking one fills in its instructions, to edit them. Without any alarm, it lists nothing: the description of
  `set` has an example.
- A level (or `all`) that is typed in full closes the menu, so that `Enter` runs the command. `/context alarm set 300` then also
  removes the instructions of 300.
- `alarm off` and `alarm on` without a space also close it, since they run as they are.
- `alarm` typed in full keeps the menu, as commands with options do in `pi-supercompact`: a space then shows `remove` and `set`.
  To only show the alarms, `Enter` is pressed twice, just as after picking `alarm`.
- Accepted: `/context alarm set 30` and `Enter`, with an alarm at 300, fills in 300. The user sees it before it runs.

## Behavior

- Alarms that are off count as not there. Turned on again past its level, an alarm comes at the next step, unless it or a higher one has
  come since the last compaction.
- Only the highest alarm passed comes. It comes once, and again after the context was compacted or has been below its level. After a
  higher one, lower ones don't come until then.
- While the agent works, it gets the message before its next step. When idle, the message waits for the user's next one and does
  not start a turn.
- Line breaks in instructions become spaces: the input box completes only its first line.
- The `alarms` of a trusted project replace the global ones, so `[]` turns them off there.
- `atTokens` is rounded to whole thousands. Instructions of only spaces count as none.
- Invalid entries give a warning and are skipped. Below 1000 tokens is invalid: it is most likely 300 for 300k. An invalid flag gives a
  warning and is ignored (0.2.0 used 300k then).
- The old setting `alarm` is ignored without a warning: it was public for two days, and the changelog says it.

## Changes (`packages/pi-context-available`)

- `src/alarm.ts`: `Map` from thousands of tokens to instructions instead of `{ on, tokens }`, under a new `globalThis` key, since a
  `/reload` from 0.2.0 leaves the old shape. `details.atTokens` in the message stays in single tokens.
  The levels that are off are a separate `Set` under its own `globalThis` key: the alarms themselves keep their shape, so a session that
  already runs this 0.3.0 keeps its alarms at a `/reload`. `wasTold` counts a message for the same or a higher level.
- `tests/alarm.test.ts`, `README.md`, `AGENTS.md`, `CHANGELOG.md`, version 0.3.0.

## Left out

- Saving alarms from the command, named sets of alarms, a percentage as the level, several `--context-alarm` flags.
- Telling again when only the instructions change: the user can just say it.

## Checks

- Unit tests, each new behavior broken once on purpose.
- In a real Pi with a fake model: the menus step by step, two alarms passed, `/reload`.

## To keep in mind

- The message is added at `turn_end`, so it needs no queue and starts no turn. It is a new one at the end of the conversation, so it costs
  no prompt cache. It must stay in the context as sent.
- Whether the agent was told is read from the conversation, so it follows `/tree`, a resume and a compaction.
- Accepted: if the level is crossed in the very step that applies a section compaction, one unneeded line can appear.
- A similar alarm for the workers of another project is in `/workspace/projects/support/projects/practorium/context-alarm.ts`
  (flags, only for workers, tells a leader). It stays as it is.
