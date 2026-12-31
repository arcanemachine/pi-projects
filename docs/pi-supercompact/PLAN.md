# Section compaction

## Purpose

Let the user compact part of a conversation instead of all of it: from a message to now, from the start to a message, or
between two messages. The summary is written "like supercompaction": by the same model with the full conversation in
context, not by Pi's summarizer.

Limits the user set:

- "Only I would do the compaction for now." No agent tool, trigger, marker or permission is wired in.
- Part of `pi-supercompact`, not a new extension and not `/tree`.
- Works with any provider. `claude-bridge` and `opencode-go` DeepSeek Flash are the test pair.
- Pick a start and an end from a flat list of the current branch, with a running token count per row. After the start is
  picked, the count restarts from it. Agent messages can be shown too.
- "Make sure the padding works."
- "Don't estimate savings before compaction (maybe estimate at the end, e.g. chars / 4)."
- "Agents always fuck up": one pass is not enough. Two forks that "communicate with each other, or argue", like the
  user's `pair` and `cut` skills.
- One simple confirmation at the end, quoting about 10 words of the first and last message, with the savings.

## Verified

Tested on Pi 1.12.0, on both providers, in a live RPC session:

- `ctx.modelRegistry.streamSimple()` with the projected messages, one more user message and the session's own ID reads
  almost everything from the cache, and the next real turn still does too. With a new ID, the first call reads almost
  nothing. The model cannot run tools this way, and nothing is written to the session.
- `appendContextEdit()` on the running session manager, then `ctx.navigateTree()`, applies to the next request.
- Both providers accept the resulting two user messages in a row, and answer from the summary.
- Both also accept a range inside a tool loop that starts at an assistant message: its content becomes the summary text,
  its stop reason stays `toolUse`, and another assistant message follows. Later tool calls work.

`pi.appendUsage` needs Pi 1.8.0, so the package's minimum rises from 1.5.1 to that.

## Changes: pi-supercompact

### `src/section.ts` (new): what can be picked, and what is replaced

Plain data in and out.

- Build **rows** from `buildSessionProjection().entries`, so they show what the model sees: after the last compaction,
  with earlier edits applied and hidden messages left out. A row is a user message, or an assistant message together with
  its tool results. Other visible messages (custom messages, `!` commands) belong to the row before them. Those before
  the first row, such as a compaction summary and supercompact's message after it, cannot be picked and stay.
- Each row has its first line of text (or its tool names), its role, and its token estimate from Pi's `estimateTokens`
  (chars / 4). One method everywhere, so the numbers add up.
- A picked message covers everything up to the next listed row. With agent messages hidden, a user message therefore
  includes its replies. With them shown, each message covers only itself and its tool results.
- For a range, list the entries to replace. Pi can edit user, assistant, tool-result and custom messages. Anything else
  in the range (`!` commands, branch summaries) stays as it is.

### `src/section-summary.ts` (new): writing and checking the summary

Two threads of model calls share the conversation as their prefix. Neither sees the other's reasoning, only its text.

1. **Writer** drafts the summary in `<summary>` tags.
2. **Checker** compares the draft with the original messages and tool results. Each point must quote the message that
   proves it and say what goes wrong otherwise. It reports what is wrong, invented, missing and needed later, or
   unnecessary. "Nothing to change" is a good answer. Its last line is `Agreed` or `Not agreed`. The first check must
   list what it compared: DeepSeek Flash once answered a bare "Agreed" to a draft that lacked the cause and the fix.
3. The writer answers every point: it fixes it, or declines it with the reason, and sends the new version. The checker
   answers that in the same thread.
4. At most three checks. If they still disagree, the confirmation says so and shows the open points.

Code, not the model, checks that each reply finished normally, has no tool call, and has the tags or the verdict. A reply
that fails gets one retry, then the run stops with the reason and changes nothing. A summary that is not smaller than the
section is refused.

The module receives the messages and a function that calls the model, and imports nothing from `index.ts`. Its prompt has
its own rules, in the spirit of supercompact's: verified facts apart from reports, constraints, exact paths and values,
and the reasons for decisions. It names the first and last message of the section by quoting them, says what lies outside stays word for word and must not be
repeated, and asks for the current state and open work only when the section reaches the end.

### `src/section-picker.ts` (new): the screens

- **Picker** (`ctx.ui.custom`): one list for both steps. Up/Down, PageUp/PageDown, Home/End, Enter, Tab to show agent
  messages, Esc to go back or cancel. It scrolls to fit the terminal.
- Columns are padded with `visibleWidth` and cut with `truncateToWidth`: the token column is right-aligned to its widest
  value, and no line is wider than the terminal, also with emoji, CJK text, tabs or a narrow window.
- **Progress:** `BorderedLoader` with the current step ("Writing", "Checking 1 of 3"). Esc aborts.
- **Confirmation:** the text below, with `Yes`, `View summary` (Pi's editor, so that it can also be changed) and `Cancel`.

```
Compact this section?

From: "first ten words…"
To:   "first ten words…"

~9k → ~1k tokens (saves ~8k)
```

### `src/index.ts`

- `/supercompact section [instructions]`, a menu entry, completion and usage text.
- Refuse outside the TUI, while the agent runs, while a supercompaction is active, without a model, without rows, or when
  the session manager lacks `appendContextEdit` or `branch` (the extension type is read-only, so check at run time).
- Move the body of the `context` handler to a function that the section code also calls, so the forks see the messages a
  normal request has, and hit its cache. The handler's behavior does not change.
- **Apply**, after the usage is recorded and without awaiting anything before the last step:
  1. Check that the agent is idle, no supercompaction is active, the range is still on the branch, and no compaction was
     added. Otherwise stop, and offer the summary in the editor so that it is not lost.
  2. Remember the leaf. Put the summary in the first replaced entry, hide the others, and add a marker entry with the
     entry IDs and sizes.
  3. Move the leaf back to the remembered one, and only then navigate to the marker. A navigation that is cancelled or
     throws therefore leaves the conversation as it was.
- A turn that starts while the forks run (another extension can start one) aborts them.
- The marker is shown as one line in the chat. The forks' usage is recorded with `pi.appendUsage`.

README, CHANGELOG, tests, and a minor release.

## Changes: pi-tree-editor

It cannot replay `context_edit` entries, so saving fails when one lies in the rebuilt part. Pi writes them itself too.

- Replay them with `appendContextEdit`, with the target remapped as for labels.
- Remap the target in `buildCandidate` too, so that the check before saving sees the same context.
- Drop one whose target the user removed or changed in any way (text, reasoning, unsigned edit, removed block): the
  user's change is newer.
- Skip `usage` entries, which it cannot replay either. The originals stay in the session, and Pi adds up the usage of all
  entries, so a copy would count twice.
- Tests and a patch release.

## Left out

- **Saving "to here" as a Pi compaction entry.** Edits do the same job for every range, with one code path and none of
  supercompact's compaction hooks. An earlier compaction summary then stays above the new one.
- **Child Pi processes for the forks.** They load every extension, can run tools, and need cache and bridge workarounds.
- **A different model as the checker.** It would read the whole conversation uncached. Could become a setting.
- **An undo command.** `/tree` to a point before the marker shows the original messages again.
- Anything for agents, better `/tree` summaries, and changes to the tree editor's screens.

## Checks

- Unit tests: rows, ranges, token counts, padding at several widths, the writer/checker exchange with a fake model
  (agreement, objection, three rounds, retry, abort, no shrink), and applying to a real in-memory `SessionManager`.
- `scripts/live-pi`: the whole flow in a real terminal, at 120 and 60 columns.
- Both real providers: a session with known facts, one of them only in a tool result. Ask for them after compaction, and
  read the cache numbers of the forks and of the next turn.
- Plant errors in a draft (a wrong value, an invented fact, a missing constraint) and see whether the checker finds them.
- Each package's own verification commands.

## Status

Released in pi-supercompact 0.9.0 and pi-tree-editor 0.1.11. A system prompt that another extension puts in place is
copied from the last request, so that such sessions reach the cache too.

# Picking in either direction

## Purpose

The user found the picker confusing: only their own messages are listed, and nothing says that a pick includes the
replies, so picking one message twice looks like picking nothing. They also want to pick from bottom to top, with the
wording following: "compact this message and everything after it", "compact to this message and everything before it".

## Changes: pi-supercompact

### `src/section-picker.ts`

- The first Enter marks a message. The cursor then moves up or down from it, and the section is everything between the
  two, with the replies to the lower one. A second Enter confirms. Escape goes back to the first step.
- After the mark, each row's count is the size of the section if the cursor stopped there, above and below the mark.
- The marked row keeps a `•` where the cursor row has `>`.
- The title says what Enter does. In the first step: `Compact a section: pick its first or last message`. After that, the
  first line that applies:

| Selection                             | Title                                                 |
| ------------------------------------- | ----------------------------------------------------- |
| Only the marked message               | `Compact this message and its replies`                |
| From the first listed row to the last | `Compact the whole conversation`                      |
| Mark above, cursor on the last row    | `Compact the marked message and everything after it`  |
| Mark below, cursor on the first row   | `Compact the marked message and everything before it` |
| Anything else                         | `Compact these 3 messages and their replies`          |

- The first and the last title mention replies only when there are some. With agent messages listed, each message counts
  by itself.
- The confirmation quotes a single message once, as `"…" and its replies`. Otherwise `From:` and `To:` stay.

### `src/section.ts`

- The note above a summary says where the originals are, as supercompact's own message does: which entry IDs, in the file
  at `$PI_SESSION_FILE`, to search only when a detail is missing, and never to read whole. Only when the session is saved.
- The marker leaves out `to` when one message was picked, and the chat line then shows it once.

README, CHANGELOG, tests, and release 0.10.0.

## Left out

- Separate commands or keys for "everything before" and "everything after": Home and End do that after the mark.
- An undo command, as before.

## Checks

- Unit tests: both directions, with the same result for the same two messages; counts on both sides; every title; an agent
  message as the mark while the others are hidden; padding as before; the note with and without a session file.
- `scripts/live-pi`: both directions on screen, and the request after applying.
- One real run on DeepSeek Flash: ask for a detail that the summary leaves out, and see whether the agent finds it in the
  session file without reading it whole.
