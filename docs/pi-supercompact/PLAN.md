# Next

Groundwork that lets an agent, or a sub-agent, look after its own context. The user wants small tools that work alone and combine
through flags: no extension knows about another, everything is off by default, and there are no rules for agents about when to use
them. In this order:

1. `pi-subagent`: show the context size ("150k tokens of context") when a sub-agent finishes and in its progress reports. Pass extra
   Pi flags, set per agent type. Sub-agents already load the user's extensions, with `context_available_show` and both
   `supercompact` tools, but have no permission to compact.
2. `pi-supercompact`: done in 0.17.0. `--supercompact-agent-allow` gives the agent that permission for one Pi process, and a hidden
   line tells the agent whether it may compact: at the start if it may, after each change, and again after a full compaction.
3. `pi-context-available`: the alarm, see `docs/pi-context-available/PLAN.md`, plus a flag that turns it on.

# The agent's own plan for the next compaction

Status: released locally as `pi-supercompact` 0.19.0, reviewed by `neon`.

After a compaction, an agent knew only from the summary whether and when to compact again. The user does not want this in
`AGENTS.md`: it belongs to one session. The context alarm stays separate: it goes by size, this is the agent's own plan.

- Both tools, `supercompact` and `supercompact_section`, take `compactNext`: when to compact next, or that the agent knows of no
  signal. Required, since an optional field is the one that gets forgotten. JSON Schema cannot say "required with `sections`", so
  the code checks that.
- The extension gives it back word for word after the compaction, so no summary can lose it.
- At the next compaction, the agent is reminded of its last plan: in the list, and in the request of `/supercompact run`. Worded as
  a reminder, not an instruction. It is read from the agent's own tool calls on the branch, so nothing is stored.
- `/supercompact force` does not ask the agent, so the last plan is carried over.
- After sections, the note also says what was achieved: "Context went from about 250k to 80k tokens." Without a known size, that
  sentence is left out. The note now also comes in the middle of a run, without telling the agent to go on.
- Full supercompaction: no sizes, since Pi does not know the new one yet.
- Nothing changes for compactions that the user starts from the list.

First real use, on Opus in a long conversation: three parts at once took about a minute. The context went from 321k to 136k tokens;
the note had estimated 157k. Each side call sent at most about 6k new tokens, and the rest was sent again once.

A fresh `neon` compared the three summaries with the originals. The summaries were safe to go on from:

- No wrong test claims. One wrong detail: invalid `/context alarm` arguments show an error and change nothing, they do not fall back
  to 300k.
- One proposal of the agent was listed among the user's decisions (the fallback for an invalid `atTokens`).
- Two findings called serious were not: messages after the parts had settled both, and the reviewer had not been given those. Next
  time, give it the later messages too.
- Some points were listed as open "when the section ended" although later messages had settled them. The prompt already asks to
  leave those out. Harmless, so the prompt stays as it is.

# Section compaction



## Next: a clear command menu, two fixes, and a paste extension (agreed with the user, not built)

Order: compact, the user runs `/reload`, then build. `pi-supercompact` 0.20.0 is published.

### 1. Command menu

The first level shows only these commands, in alphabetical order. The options of a command appear after a space. The old names
(`agent-driven-allow`, `agent-driven-allow-once`, `agent-driven-deny`, `auto-enable`, `auto-disable`, `section --undo`) go away, without
aliases. `-c` and `-s` still work, but are not listed. The setting `automatic` keeps its name. Exact texts, approved by the user:

```text
abort            Cancel a compaction being prepared or running
agent-driven     Control whether the agent may compact on its own
  allow            Allow the agent to compact during this session
  allow-once       Allow the agent to compact one time
  deny             Do not allow the agent to compact during this session
auto-when-full   Compact automatically when the context is nearly full
  off              Turn off during this session, overriding settings
  on               Turn on during this session, overriding settings
force            Summarize the full conversation now; no wrap-up or undo
  --continue       Let the agent continue its work after compacting
  --stop           Have the agent wait for you after compacting
run              Wrap up and summarize earlier topics in the background
  --continue       Let the agent continue its work after compacting
  --stop           Have the agent wait for you after compacting
section          Pick specific messages to replace with a summary
  --agent          Let the agent pick which messages to summarize
status           Show compaction settings and activity
  hide             Hide supercompact status in Pi's footer
  show             Show supercompact status in Pi's footer
undo             Restore messages replaced by the latest run or section
```

Plain `status` no longer toggles the footer. It prints, only for the user, whether the agent may compact and where that comes from
(this session, one time, flag, settings), whether `auto-when-full` is on, and what is running. It works with the footer hidden: the
user wants to get rid of the footer status.

### 2. The hidden permission line stays behind as the last entry in `/tree`

Happens when another extension handles the user's message, or no model or login is available: the line is written on `input`, before
Pi checks that. Idea: write it in `before_agent_start`, which Pi only calls after those checks. To test: it must still land before the
user's message, and Pi may hold back messages sent at that point until the end of the turn.

### 3. "The agent is preparing..." stays when the agent decides not to compact

Right when the agent asked the user something. But when nothing is worth compacting, the agent is told not to call the tool, so the
line stays. Give it a way to decline through the tool, such as an empty `sections`.

### 4. Paste (its own small package)

Pi folds pasted text of more than 10 lines or 1,000 characters into `[paste #1 1200 chars]`, without a setting (`handlePaste` in the
`Editor` of `pi-tui`). Two modes: never fold, and unfold when the same text is pasted a second time, like Claude Code. Off by default
in the package, never fold for the user. Not tried yet in Pi's editor; the user's other extensions may also replace the editor.

## Full supercompaction the way sections work (done in 0.20.0)

The user's idea: why use Pi's compaction, with its arbitrary 20k tokens kept, if a section over everything could do a better job?
Decided by the user: if the test is all green, switch over. The new style is the default. Not a setting only to go back to the old
style: either several styles that can be configured, or the old one is removed if it does not earn its keep, which the user leaves to
the agent. Document the switch. If the new style works better, remove the old one.
The agent's choice: no style setting. `pi-supercompact` 0.19.0 is the last version with only the old style, and the way back. The
changelog and README of the version that switches say so. What the test shows the old style is still needed for stays.

For it: runs in the background, can be undone, the same checks, one mechanism instead of two, and the agent picks the cut where the
current topic starts instead of after a number of tokens.
Against it: Pi's compaction is still needed when the context is nearly full, and sections cannot replace a summary made by Pi.

Test, with files in `/tmp/supercompact-quiz/`:

1. A `fork` sub-agent with the whole conversation (sub-agent 29) wrote 24 questions to `questions.md` and the answers to
   `answers.md`. The agent must not read the answers.
2. The agent compacts its session with one section over everything, then answers from memory, without tools, in
   `my-answers-section.md`.
3. The fork grades the answers, and checks the summary for what is wrong, missing or made up. A fresh `blind` sub-agent compares
   the summary with the originals in the session file, including the later messages.
4. The same quiz after a full supercompaction, in a copy of the session from before (`session-before.jsonl`), on Opus.
5. Compare scores, cost (`scripts/check-cache`) and size. Report to the user, then build or not.

Result: a tie on quality. 24 questions: section 18 right and 6 partly, full 19 right and 5 partly, none wrong, all trick questions
right in both. Neither the fork nor the fresh reviewer found a serious fault in the section's summary. One run each, so no proof of a
difference. Cost: in the copy, which started with a cold cache, the decision, the summary and the check each sent ~117k tokens again,
because they shared no earlier request. With the section, the agent's own turn comes first, and the side calls read from it.

Real runs on Haiku through Claude Bridge, from a cold cache: the history was sent once, and every side call read it, also with a
message from the user in between. That needed a fix: in the first run of a session, the bridge has not saved its state yet, so the
summary now waits until the agent has finished.

Known and left: if the agent ends its turn without picking, "The agent is preparing..." stays until the user writes or aborts, since
it may be waiting for an answer. `force` as the first action in a cold session sends the history for each of its three calls.

Built for 0.20.0:

- `/supercompact run` and the automatic preparation send one request with the list, the preparation and the rules. The agent prepares,
  then calls `supercompact_section` with one section from the start to where the current topic begins. `--continue` and `--stop` stay.
- The writer and the checker do not agree: the latest version is used, with a warning, since it can be undone.
- Removed: the tool `supercompact` and its confirmation dialog. With `agentRequestsRequireConfirmation`, the agent may not compact by
  itself.
- `/supercompact force`, also the automatic one at 90%, still uses Pi's compaction: it is for a context that is nearly full, and
  replaces earlier summaries by Pi, which a section cannot.
- Escape while the agent prepares or picks cancels.

Checked before: Escape in a real Pi with a fake model. During preparation, decision and summary it ends a full supercompaction
cleanly. During the check, and while a section is summarized, it cancels nothing; `/supercompact abort` does.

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
- The title starts as `Compact a section: pick one end`. After the mark it counts what is selected: `Compact 1 message +
agent responses`, `Compact 3 messages + agent responses`, or `Compact all messages`. Responses are mentioned when the
  section covers messages that are not listed. The user found longer wording too much.
- The confirmation repeats that line as a question, quotes one message or both ends, and shows the size before and after.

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

## Status

Released in pi-supercompact 0.10.0.

# Follow-up: background work, a visible result, better estimates

Status: released in pi-supercompact 0.11.0.

## Purpose

After the first real use (179 entries), the user reported:

- "It took quite a while. Could we not have kept this session going and then just let the compaction run in the
  background and then apply?"
- After it was applied, "all I see are the words navigated to the selected point"; there should be a user-facing
  "compaction has been applied" message.
- "We should say somewhere that token numbers are estimated", and perhaps estimate from the known token budget.

Limits: only the user starts and confirms it. On-screen wording stays short. No undo command, no `--agent`.

## Measured

- Forks during a normal turn with the session's own ID: fine on DeepSeek. On Claude Bridge both the user's turn and the
  fork end with "Conversation replaced" (2 of 2 runs).
- Forks with the ID `<session ID>-section`: both finish on both providers. On the bridge, the first fork call then
  misses the cache (wrote 16,070 tokens, read 4,908). After copying the bridge's saved state to the new ID, it wrote 56
  and read 20,920.
- Characters / 4 said the real section held 151k tokens; the context really shrank by about 249k. Scaled by the real
  context size / the estimate of the whole context (1.67), the estimate is 251k. One conversation, on Opus.
- The marker line does render, but as plain text right above Pi's "Navigated to selected point". Pi's `showStatus`
  replaces the text of the last status line, so a notification right after navigating should replace that line.

## Changes (`packages/pi-supercompact`)

### `src/index.ts`

- After the pick, the command returns and the forks run in the background. The conversation sent, the model, the
  thinking level and the system prompt are captured at the start, so every fork call has the same prefix.
- `agent_start` no longer aborts the forks. `session_shutdown` still does, and drops a finished summary before it
  updates the status. Pi invalidates `ctx` and `pi` right after that event, so nothing in the background touches them once
  the run was stopped with `SESSION_ENDED`: no status, notification, usage entry or cleanup through them.
- Status while working: `Section: writing the summary 🗜️ ` and so on, from the existing steps. When finished:
  `Section ready: /supercompact section 🗜️ `, plus one notification. No dialog opens by itself. It has its own status key
  (`pi-supercompact:section`), so it does not hide the permission status.
- A summary that is not smaller than the section is refused when the forks finish, and again after an edit.
- `/supercompact section` with a finished summary opens the confirmation: Yes / View or edit the summary / Discard.
  Escape keeps it for later. While the forks work, the command says so. Both are checked before the
  idle check, which only guards a new pick and applying.
- `/supercompact abort` cancels either, and never stops an agent turn because of them.
- Applying needs an idle session, else it asks to wait and keeps the summary. The check that all entries can still be
  replaced stays, and still shows the summary to copy when it fails.
- After applying: the notification `Section compacted. The agent now sees the summary.`
- The marker gets the summary text and renders like Pi's compaction row: a box with `[section compacted]`, the sizes, the
  two ends, and the summary when expanded. Markers from 0.9.0 and 0.10.0 have no summary and still render.

### `src/claude-bridge.ts` (new)

- Only for the provider `claude-bridge`: the forks of one run share a new random ID, and the bridge's saved state is copied
  to that ID first and deleted afterwards. A fixed ID would fail the second time: the bridge loads the saved state of an
  ID only once per process. Same approach and validation as pi-subagent's `seedClaudeBridgeForkState`; the
  packages are independent, so the code is copied. If the copy fails, the forks still run, uncached.
- Other providers keep the session's ID, which some need for their cache.

### `src/section.ts`, `src/section-picker.ts`

- Sizes are scaled by `ctx.getContextUsage().tokens` / the estimate of the whole context including the system prompt.
  Without a known context size, the factor is 1. Right after a section compaction, Pi itself only estimates until the
  next reply, so the factor is then about 1 too. That is accepted. The same factor applies in the picker, the confirmation and the marker.
- Wording: `~250k → ~3k tokens (estimated)` in the confirmation and the marker, and `Token counts are estimates` in the
  picker. The README explains the method.

### Tests, README, changelog; release 0.11.0

## Left out

- Applying by itself at the end of a turn (`agent_before_settle` accepts context edits): the user confirms every summary.
- A percentage instead of tokens: the scaling already uses the known context size, and tokens compare with the footer.
- Pausing forks while the agent responds: not needed with a separate ID.
- Keeping a finished summary across a restart or `/reload`.

## Checks

- Tests for: a turn during the forks, one prefix for all calls, a finished summary kept while busy, discard, abort,
  shutdown, entries gone at confirmation, no use of `ctx` or `pi` after shutdown, two runs in one
  session with different bridge IDs, abort during a turn leaving the turn alone, an old marker, bridge state copied, invalid
  and removed, scaling with and without known usage.
- `scripts/live-pi`: typing and sending while the forks work, then applying; the result row collapsed and expanded.
- A real overlap on Claude Bridge and DeepSeek, with cache use, and recall after applying.

## Settled by reading Pi 1.12.0

- OpenAI providers keep no state per session that overlapping requests could break: Codex opens a second WebSocket when
  the first is busy.
- `getContextUsage()` returns null tokens after a full compaction until the next reply.
- A command's context stays valid after its handler returned, until the session is replaced or reloaded.

## Outcome

- The bridge's state is copied without validation, since the bridge validates it when loading. It saves the state again
  after its process has exited, so the copy is removed twice: at the end, and 10 seconds later.
- Real runs on DeepSeek Flash and on Claude Bridge with Sonnet: a turn with a tool call ran while the forks worked, all
  finished, the forks read nearly everything from cache, and three recall questions were answered after applying.
- Not run on Opus or an OpenAI provider.

# Follow-up: apply by itself, and a spinner

Status: released in pi-supercompact 0.12.0.

## Purpose

The user tried 0.11.0 and reported:

- After the pick, "I didn't see anything", because the status is in the footer: "I thought maybe it would show super
  compaction with that little loading spinner thingy", like Pi's own "Working".
- Confirming a second time: "I thought it would just automatically apply. … I'm not going to read those transcripts most
  of the time. I'm trusting that we have a good process … maybe there could be like a setting … make the user review this
  and I would default that setting to off".

This reverses "the user confirms every summary" from the part above.

## Changes (`packages/pi-supercompact`)

### `src/index.ts`

- A job has one state: `summarizing`, `review` (waits for the user), `waiting` (for the agent to finish) or `applying`.
- A finished summary on which the forks agreed is applied without asking: at once when the session is idle, otherwise
  after the next `agent_settled`. One function does this for both, with the checks that exist: idle, no other
  supercompaction, all entries still replaceable. If the session is busy, it stays in `waiting`.
- After `agent_settled`, applying starts in a `setTimeout(…, 0)`: Pi's own listeners finish first, and would otherwise
  draw the output of `!` commands twice. The timer checks that the job is still the current one, and in `waiting`.
- While `applying`, nothing starts it a second time.
- `navigateTree` can throw, also when a prompt is just being prepared, which `isIdle()` does not show. If the session is
  busy after a throw, the job goes back to `waiting`; the next `agent_settled` tries again. Any other error ends the job
  with a notification. If another extension cancels the navigation, the job goes to `review` and says so, instead of
  trying again after every turn.
- The confirmation remains for two cases: the forks did not agree after three checks, or the setting asks for it. Then
  `/supercompact section` opens it as now. After "Yes" while the agent runs, the job goes to `waiting`.
- `/supercompact section` in `waiting` or `applying` opens nothing, and says that the summary is applied when the agent
  finishes and how to cancel.
- When the section is gone: a warning, and the job ends. The editor with the summary to copy goes: it would open while the
  user types, and a summary of a section that is gone has little use.
- The footer status is replaced by a widget above the input (`ctx.ui.setWidget`), with pi-tui's `Loader`:
  - `⠹ Compacting section: writing the summary… (/supercompact abort to cancel)`, and the other steps;
  - `⠹ Compacting section: waiting for the agent to finish…` when only applying is left;
  - without a spinner: `Section ready: run /supercompact section to check and apply it`.
- The widget wraps the `Loader`: `dispose` calls its `stop()`, so nothing keeps running after the widget is removed or the
  session ends, and `render` leaves out its first, empty line, since Pi already puts one above widgets.
- The notification "The section summary is ready" stays only for the confirmation, and names the reason when the forks did
  not agree.

### Setting

- `reviewSections` in `pi-supercompact` settings, `false` by default. Read and validated with the others, global and per
  trusted project.

### Tests, README, changelog; release 0.12.0

## Left out

- `agent_before_settle`, which could add the edits without navigating: it works only at the end of a turn, so an idle
  session would need the other way as well.
- A command or flag for the setting. A setting is what the user asked for.
- `/supercompact section --agent`, which comes next and separately.

## Checks

- Tests for: applied when idle; applied after the turn when busy; still busy after `agent_settled`; a second
  `agent_settled` while applying; a throw while busy and otherwise; cancelled by another extension; confirmation when the
  forks disagree, and with the setting; "Yes" while busy; the command while waiting; section gone; abort and shutdown
  while waiting; the setting valid, invalid and absent; the spinner stopped on every way out.
- `scripts/live-pi`: the spinner alone and beside "Working…"; text typed in the input stays when the section is applied.
- One real run on DeepSeek and on Claude Bridge with a turn meanwhile.

## Settled by reading Pi 1.12.0

- Navigating leaves open dialogs, the focus and typed text alone.
- A command's context stays usable until the session is replaced or reloaded.
- Accepted: `/tree` shows the conversation as it was when it opened. If a section is applied while it is open, choosing
  the old position goes back to before the compaction. Extensions cannot see that it is open. The README says so.

## Outcome

- An unexpected error while applying keeps the summary for another try, instead of ending the job.
- Settings that cannot be used turn `reviewSections` on.
- A waiting section is also applied when a full supercompaction ends without another turn: `updateStatus`, which runs after
  every change of its state, starts that.
- Real runs on DeepSeek Flash and on Claude Bridge with Sonnet: the section waited for a turn that ran meanwhile, applied
  itself, and three recall questions were answered. Not run on Opus or an OpenAI provider.

# Follow-up: the agent picks the section

Status: released in pi-supercompact 0.13.0.

## Purpose

`/supercompact section --agent [hint]`: the user starts it, and the agent picks the section. In the user's words:

- "The agent doesn't have to rush to do it. The agent's in control."
- "Maybe it could be kind of like a tool call where it's like the user said this, if you know what to compact, then do it.
  Otherwise, ask the user."
- "Sure optional hint."

Running the command is the permission: no picker or confirmation follows, unless `reviewSections` is on or the forks do not
agree. The agent can never compact a section without that command.

## Changes (`packages/pi-supercompact`)

### `src/index.ts`

- The section job gets two earlier states, so that abort, shutdown and the rest handle them in one place:
  - `picking`: the agent has the request. It has no pick yet. Widget, without a spinner, since it can wait for the user:
    `The agent is picking a section (/supercompact abort to cancel)`.
  - `queued`: the agent picked, and its turn has not ended.
- `section --agent [hint]` needs what `section` needs: the terminal interface, a model, an idle session, no section job in
  any state, no supercompaction. Also at least one user message to list, and the new tool being available
  (`unavailableToolsMessage`). It reads the rows, starts the job in `picking`, and sends the request below as a hidden custom
  message that starts a turn.
- `picking` and `queued` end with `/supercompact abort`, `session_compact`, `session_tree`, `session_start` and
  `session_shutdown`: the listed messages may be gone. There is no limit on turns; the widget shows that it is still open.
- While a job is `picking` or `queued`, `/supercompact section`, with or without `--agent`, only says so and how to cancel.
- New tool `supercompact_section`, registered once like the other two. Description: "Compact the part of the conversation
  you picked. Works only after the user runs /supercompact section --agent." Parameters: `from` and `to` (numbers from the
  list, both included, in either order) and optional `instructions` for the summary. Outside `picking` it fails with the
  reason. A number that is not in the list fails and names the valid range; the job stays in `picking`.
- The tool only records the pick (`queued`). The forks start at the next `agent_settled`, deferred like applying: during the
  turn, the conversation ends in a tool call without its result, which the forks could not send. From there on it is an
  ordinary section job. If a full supercompaction is active then, it waits for that like a `waiting` job does.
- The section covers what the list showed when the command ran. Messages exchanged about the choice are never part of it.
  When the last listed message is picked, `messageAfter` comes from the conversation as it is when the forks start, so the
  prompts do not say that the section ends where the conversation ends.
- Tool result: `Compacting <description>: "…" to "…". It runs in the background after this turn; do not wait for it.` One
  quote when one message is picked.
- The request leaves the agent's context through `removeWorkflowMessages`, by ID: it is kept through `picking` and until the
  turn that made the pick settles, then dropped. After a restart there is no job, so it is dropped too.
- Autocomplete: `section --agent [hint]`, "Let the agent pick the part to compact". Usage text too.

### `src/section-agent.ts` (new)

The request, with one numbered line per user message:

> The user ran `/supercompact section --agent`. Pick one part of this conversation to compact: forks of you replace it with a
> checked summary, and the rest stays word for word.
>
> Hint from the user: …
>
> - Pick something finished, bulky and unlikely to be needed in detail, not open work or what comes next.
> - Clear choice: call `supercompact_section`, and tell the user in one line what and why. Unclear: ask the user first.
> - Nothing worth compacting, or the user drops it: say so, and don't call it.
>
> Each number is a user message plus all agent responses up to the next one. Sizes are estimates.
>
> 1  ~2k  Prepare the release, never edit…
> 2  ~21k  cart.test.mjs is failing…

Message texts are cut at 80 characters.

### Tests, README, changelog; release 0.13.0

README: "Only you can start it: agents have no tool for it" and the list of registered tools change. It also says that
`agent-driven-allow` covers only full supercompaction.

## Left out

- The list opening with the agent's choice selected, as first proposed: the user wants the agent to do it.
- A made-up tool call that carries the guidance: the agent would see the same, but some providers may not accept a message
  that the model never wrote. A tool call without arguments that returns the guidance: an extra round trip.
- Agent messages in the list: it would grow by hundreds of lines. One very long agent run therefore cannot be split.
- Letting the agent quote messages instead of numbering them: quotes can be inexact or ambiguous, and it would not see sizes.
- Extending the `supercompact` tool: its arguments and permission rules are about the whole conversation.
- `agent-driven-allow` covering sections, sections without the command, and an undo command: a later step.

## Checks

- Tests for: every way out of `picking` and `queued`; the tool outside `picking`, twice, with numbers out of range and
  reversed; the last message picked, with `messageAfter`; a question to the user in between; the forks starting only after
  the turn settles; a full supercompaction in between; no user messages; the tool switched off; the request in context
  while needed and gone afterwards; autocomplete; the hint; `reviewSections`.
- `scripts/live-pi`: the whole flow with a fake model, once picking directly and once asking first.
- Real runs on DeepSeek Flash and Claude Bridge: does the agent pick a sensible section, and ask when the hint is unclear?

## Outcome

- The request to the agent differs from the text above: it names the user's standing rules among the things to leave alone,
  and asks for the topic instead of the number, since only the agent sees the list. `instructions` is only for what the user
  asked for: a list that Sonnet wrote itself may have cost its summary a detail (one run).
- `section --agent` while an earlier section waits for review says so, instead of opening that one.
- Eight real runs on DeepSeek Flash and on Claude Bridge with Sonnet, in a short conversation. With an unclear hint, both asked
  first. Without a hint, three of four picks were the finished bug fix. DeepSeek once took the turn with the user's standing
  rule, which also held a large log; its summary kept the rule. The words about standing rules were added after that run and
  have not been tried on a real model.
- Not run on Opus, an OpenAI provider, or a long conversation.

# Follow-up: check the summary of a full supercompaction

Status: released in pi-supercompact 0.14.0.

## Purpose

A full supercompaction is a one-shot: the agent writes the summary in the session, and nothing checks it, although it
replaces nearly the whole conversation. The user, about the exchange between writer and checker: "I feel like that's a good
general strategy", and "should we maybe make it configurable in terms of one-shot versus checked?"

It stays in the foreground, as agreed before: its next action would go stale in the background.

## Changes (`packages/pi-supercompact`)

### `src/index.ts`

- New phase `checking`, between `summary-ready` and `compacting`. It applies to `run`, `force`, agent requests and the
  automatic triggers alike. It is skipped when Pi has already compacted by itself after the summary turn: the messages to
  check against are gone then.
- The agent writes the summary in the session, as now. Then the exchange runs in side conversations, like for sections:
  - The checker gets the conversation up to the first summary request of this run, plus the check prompt with the summary.
  - The writer gets the conversation with that request and its reply, so it goes on from its own summary. Its side
    conversation is opened only when the checker objects, and has its own ID on Claude Bridge.
- At most three rounds. Then the latest version is used, also without agreement: there may be nobody to ask, and it is no
  worse than today's one-shot. A warning says that the checker still had points.
- The check never costs the user the compaction. If a side conversation fails, is cut off or does not fit in the context,
  the latest usable version is used, with a warning. So the automatic trigger at 90% needs no rule of its own.
- A new version must have a `Next action` section, or it counts as an unusable reply. Continue or stop stays as recorded.
- A widget above the input, as for sections but with its own key, since a section may be waiting there. Only with a UI: `⠹ Supercompacting: checking the summary (round 1 of up to 3)… (/supercompact
  abort to cancel)`.
- During the check the session is idle, so these can happen:
  - A turn starts (the user writes, or a background task reports): the check stops, since the summary, the next action and
    the choice to continue may be out of date. The request goes into a new phase, `restarting`, for the length of that turn, so
    that everything that looks for a running supercompaction still finds one: the `supercompact` tool, the automatic triggers,
    abort, Escape, `/tree` and the end of the session. When the turn has settled, the old request and its consumed preparation
    are cleared, and `beginSupercompact` starts over without a preparation, as `force` does: new decision, new summary. This
    second time it is not checked, so that it cannot go on forever, and a notification says so. If it cannot start, it says why.
  - For that, the user's `--continue` or `--stop` stays on the request until the compaction starts (today the decision
    clears it, and `run` keeps it only in the preparation), and the extra context of `run` is passed on too.
  - A compaction while `restarting` drops the restart, with a notification: the context is small again, and the first summary is
    out of date.
  - `/tree`, a new session, shutdown or `/supercompact abort`: the check and the supercompaction end, and the hidden reply
    shows again. After shutdown, nothing touches `ctx` or `pi` any more.
  - `/compact`, or Pi compacting by itself: the check stops, and `session_compact` finishes the supercompaction with the
    latest usable version. No `agent_settled` follows that would do it.
- `request.summary` stays what the agent wrote, and the checked version goes into its own field. Hiding the reply on screen
  and removing it from the context both compare with the written one, else the uncorrected version would show again, and
  stay in the agent's context after the compaction. So the written one also goes into the `details` of the compaction and
  of the restored context message, for use after a restart.
- `openSideConversations` takes the messages to send, and the usage kind (`supercompact-check` here).
- Setting `checkSummary`, `true` by default, read and validated like `reviewSections`. `false` is today's one-shot.
  Sections are always checked. Settings that cannot be used leave it on.

### `src/section-summary.ts`

- The loop of `summarizeSection` becomes a shared function that takes the first draft, the two threads, the check prompt and
  the parser. Rounds, revision and recheck prompts are shared. It reports each usable draft, so that one is left when a later
  reply fails. A stop is passed on as before and never leads to a compaction.

### `src/summary-check.ts` (new)

The check prompt:

> Another agent wrote a handoff that replaces this conversation. Check it. Agents often get handoffs wrong, and the agent that
> continues sees only the handoff and the latest messages.
>
> (the rule about text-only replies, as for sections)
>
> Recorded continuation: … / Authorized next action: … / Extra context: … (the last two only when there are any)
>
> (the summary)
>
> First go through the conversation and list what the agent that continues needs: the objective, each constraint, prohibition
> and decision still in force, open work, blockers, changed files, and exact values that the open work needs. Mark each one as
> right, wrong or missing. Then mark each claim in the handoff that the conversation does not show.
>
> Then give your points, if any. Report only:
> - what is wrong, or stated as verified but was not;
> - what is missing and the open work needs;
> - a next action that is not authorized, not the next one, or does not fit the recorded continuation;
> - what must go, because it is out of date or serves no later work.
>
> (proof for each point, and the verdict line, as for sections)

### Tests, README, changelog; release 0.14.0

## Left out

- Asking the user when the two do not agree: automatic runs may have nobody there. `reviewSections` stays for sections only.
- Asking the writer again in the session: each round would add messages to the conversation, and the check needs no trace there.
- Leaving out the check for `force` or the automatic triggers: one rule is easier to know than three, and the setting exists.
- Canceling when a turn starts during the check: a background task that reports would end an unattended supercompaction.
- Adding the checker's open points to the summary: the next agent could take a mistaken point for a fact.

## Checks

- Tests for: agreed at once; changed after a point; never agreed; a failed, cut-off and unusable side reply; a new version
  without a next action; Pi having compacted before the check; the setting off, invalid and absent; a turn (then a new decision, no second check, with the
  user's flag and extra context from `run` and `force`); the `supercompact` tool, the automatic triggers, abort and a
  compaction during that turn; `/tree`, `/compact`, abort and shutdown during the check; a section waiting at the same time; no UI; continue and stop afterwards; the original reply gone from context and display, also after a restart; the
  checker not seeing the summary request.
- `scripts/live-pi` with a fake model: the widget, a corrected summary, typing during the check.
- Real runs on DeepSeek Flash and Claude Bridge, with `run` and `force`: time and tokens that the check adds, cache use, and
  whether the checker finds planted errors.

## Settled by reading Pi 1.12.0

- Pi can compact by itself during a supercompaction: after the summary turn but before `agent_settled`, and before a new
  prompt's `agent_start`. `/compact` can come at any time in the check.

## Outcome

- After a restart, the first handoff stays in the session as an ordinary reply too. So the details of the compaction list
  every reply that the final summary replaces.
- A checker that found an error but forgot its verdict line was asked again without its own reply, and then agreed. It now
  sees that reply. This applies to sections too.
- DeepSeek often writes "- Next action" instead of a heading. Such summaries were rejected, and before the check existed,
  Pi's own summary was used in their place. All usual forms count now.
- Planted errors (a missing rule, a wrong next action, a wrong file) on the version before these fixes: Sonnet corrected
  3 of 3. On the final version, DeepSeek Flash corrected 12 of 12. Sonnet did not run again on that one.
- The check took 5 to 64 seconds, in a conversation of about 45,000 to 60,000 tokens, and read nearly all of it from cache.
- Not run on Opus, an OpenAI provider, a long conversation, or with a real automatic trigger.

# Follow-up: sections during a run, going on afterwards, and undo

Status: released in pi-supercompact 0.15.0.

## Purpose

- The user, about `section --agent`: "once the compaction finishes, I want you to continue along … If I have to come and nudge
  you, that's something we have to fix."
- A section starts only when the agent's turn has ended, and is applied only while it is idle. On a long job that gives no
  space back.
- Undo, before agents compact without being asked. The user: "If the undo is simple, then sure."

## Tried on Pi 1.12.0

- A `turn_end` handler returned `context_edit` entries and a custom entry in the middle of a run (fake model, live). The next
  request had the summary instead of the messages, and the agent went on.
- New edits with the original content, after a user message, an assistant message with signed reasoning and a tool call, a tool
  result, a custom message and an assistant message had been compacted: what the model gets was identical to before.

## Changes (`packages/pi-supercompact`)

### Start and apply during a run (`src/index.ts`, `src/section.ts`)

- `turn_end` runs after the tool results are saved and before the next request. So it does two things:
  - A `queued` job starts there, instead of at `agent_settled`: the conversation no longer ends in a tool call without
    its result.
  - A `waiting` job is applied there: the handler returns the edits and the marker, after the entries already proposed. That
    goes for sections the user picked, too. The checks stay: no supercompaction, all entries still replaceable.
- It applies only when the turn had tool results, since then the run surely goes on. After the last turn of a run, the job is
  applied at `agent_settled`, as now, so that the agent can be told to go on.
- It comes before the check for automatic supercompaction, which is left out for that turn: its context size is the old one.
  The next turn decides with the new size.
- An idle session is still applied to at once through `navigateTree`, as now.
- `prepareSectionEdits` is split: one function builds the list of edits and the marker, for both ways.
- Nothing is proposed after an aborted or failed turn. The job then waits for the next `agent_settled`, as now.

### Going on after `section --agent`

- If the agent is still running when the summary is applied, nothing more is needed.
- If the session was idle, a hidden message starts a turn after applying: "The section you picked is compacted. Go on with
  authorized, unfinished work. If there is none, say so in one line." It stays in
  the context until `agent_settled`, since dropping it during the run would miss the cache and make Claude Bridge start over.
  Abort, `/tree`, a compaction and the end of the session drop it too.
- Not after a section the user picked in the list, and not when the summary is dropped, or the user had to review it.
- The tool result says: "It runs in the background and is applied by itself. Go on with your work meanwhile; do not wait for it."

### Undo (`src/section-undo.ts`, new)

- `/supercompact section --undo` undoes the latest section on the branch that is not undone yet. Again undoes the one before.
- For each entry in the marker, it writes a new edit with what applied before that section: the edit before it, if there
  was one (a section can hold an earlier summary), else the original content. Then a marker
  `pi-supercompact:section-undo` with the ID of the undone one, shown as `[section restored]` with the size.
- It needs an idle session and no section or supercompaction under way. If a full compaction has replaced the messages since, it
  says that they are gone. Applied through `navigateTree`, like a section.
- Later messages stay as they are, unlike with `/tree`.
- Autocomplete and usage: `section --undo`, "Bring back the last compacted section".

### Tests, README, changelog; release 0.15.0

## Left out

- Holding the run open in `agent_before_settle` until the summary is ready: what the user types would wait meanwhile.
- A choice in the tool between going on and stopping: the message covers both.
- Undoing a section by its number, a redo, and an undo tool for agents.

## Checks

- Tests for: start and apply at `turn_end`, with other extensions' entries kept; the last turn of a run; an aborted turn;
  automatic supercompaction due on the same turn; a section of the user during a
  run; going on when idle, not when running, dropped, reviewed or picked by the user; the message gone afterwards; undo of
  one, two and a nested section, after a full compaction, with nothing to undo, while busy; what the model gets being
  identical to before.
- `scripts/live-pi`: the row for a section applied during a run; undo.
- Real runs on DeepSeek Flash and Claude Bridge: an agent that keeps working after its pick, one that stops and goes on by
  itself, and undo followed by a question about a detail that the summary left out.

## Settled by reading the source

- Claude Bridge compares the history before it delivers tool results. When it has changed, it starts a new query from the
  edited history and goes on. A real run still has to show it.
- Pi draws a custom entry from `turn_end` right away.
- `event.context.canContinue` is also true when only an extension's message is pending, so it does not show that the run goes on.

## Outcome

- The request to pick and the message to go on stay in the context until `agent_settled`, also after an abort during the run.
  So the forks of a section that the agent picked see the request too.
- Real runs on DeepSeek Flash and Claude Bridge with Sonnet, two each. In the middle of a run, the section was replaced two
  steps after the pick, and the agent went on; Claude Bridge read most of the rest from cache. An agent that had stopped went
  on by itself and wrote the file it was asked for. After an undo, all four knew a detail from a log line again.
- After an undo, nothing in the context shows that the section was ever compacted. One agent, told to write a file only after
  the compaction, then apologized for having written it too early. Accepted: it takes such an instruction.
- Not run on Opus, an OpenAI provider, or a long conversation.

# Follow-up: agents compact sections by themselves, several at once

Status: released in pi-supercompact 0.16.0.

## Purpose

- The user: "agent-driven allow means agent can run its own show. … if it can super compact the whole thing. Why can't it super
  compact part of it?" With that permission, the agent chooses between a full supercompaction and sections.
- Several sections in one go: "It's just time consuming to do it multiple times. It's a parallelism wall clock time issue."
- A list that is of use on a long job. In the user's own session, one message covered 151k tokens and three releases.

## Changes (`packages/pi-supercompact`)

### The tool `supercompact_section`

- One optional parameter, `sections`: a list of `{ from, to, instructions? }`. Without it, the tool returns the numbered list
  with the guidance. With it, it compacts those parts of the last list, all at once. Parts must not overlap.
- `/supercompact section --agent` allows it once, and sends the list along. Otherwise the agent needs the permission without
  confirmation: `agent-driven-allow`, `agent-driven-allow-once` (used up when parts are accepted, not by the list), or the settings.
  With the permission that asks first, and with only a grant from `run`, the tool refuses and names the commands that the user can
  run. So there is no confirmation dialog, and nothing to share with that of `supercompact`.
- It also refuses during a supercompaction or another section job, without a model, with an empty list, and for numbers that are not
  in the last list.
- The list is forgotten when sections are applied, and by `/tree`, a compaction, and the start or end of a session.

### The list (`src/section-agent.ts`)

- A user message starts a new number, as now. So does an agent message once the current number holds 20k tokens or more, marked
  `agent:`. A short conversation looks the same as before.
- When the agent asks for it, the list ends 20k tokens before the end of the conversation, and at least before the message with
  the call: that one has no result yet, and the latest work is not finished.
- The guidance says that a part under about 5k tokens is not worth it. No check for that.
- When the sections are applied, the result of the call that returned the list is replaced with "(This list was used.)". That edit is
  not in a marker, so undo leaves it alone.

### The job (`src/index.ts`)

- A job holds `parts`, each with its pick, entry IDs, instructions and summary. All are written and checked at the same time, each in
  its own side conversations (with its own ID on Claude Bridge). They are applied together: all edits, then one marker per part, so
  each has its own row and its own undo.
- The widget shows how far they are: `Compacting 3 sections: 1 of 3 ready…`; with one part it stays as it is.
- When the agent picked, a part that fails, is not smaller, or stays disputed is left as it is, and a warning says which. The others
  go on. A section that the user picked still asks when disputed.
- `reviewSections` asks for each part of a job that the user started, and applies the accepted ones together. It does not hold up
  sections that the agent started itself.
- Only a command can navigate, and an agent acting by itself has none. So its parts are applied at `turn_end` of any completed step.
  - If that step was the last one, the handler also returns the message to go on, with `continue: true`.
  - If the agent had already stopped, the message to go on starts a turn, and the parts are applied after its first step. That one
    request still has the old context, from cache.
  - The message is sent at most once per job.
- The message to go on: "The sections you picked are summarized. Go on with authorized, unfinished work. If there is none, say
  so in one line."
- It works without a terminal interface too: the widget is skipped.

### Tests, README, changelog; release 0.16.0

## Left out

- Telling agents when to compact: the context alarm comes next, and the user can ask for it.
- Undoing several sections at once: `--undo` can be repeated.
- Settings for the limits.

## Checks

- Tests for: each permission; allow-once used up by the parts only; no list, an old list, wrong numbers, overlap; a split run; the end of
  the list; several parts at once, with one failing, one disputed, one not smaller; review of several; applied in the middle and at
  the end of a run, and after the message to go on, also when that turn fails; the list gone afterwards; undo of one of several.
- `scripts/live-pi`: an agent that compacts two parts by itself in the middle of a run, and one that has stopped.
- Real runs on DeepSeek Flash and Claude Bridge with Haiku: a long job with several finished parts and the permission; what they
  pick, wall clock time, whether they go on, and what every call cost.

## Outcome

- Real runs on DeepSeek Flash and Claude Bridge with Haiku, six in all: the agents picked finished parts themselves, went on without
  a nudge, did the job, and still knew the details from the summaries. The side conversations read nearly everything from cache.
  Two parts at once were applied after 16 seconds.
- Found there and fixed: on Claude, everything after the sections was sent again twice. Hidden messages that leave the context
  later change the history a second time. So the message to go on stays, and the request of the command is shortened in the same
  step that applies the sections.
- Agents fill in `instructions` with what they want kept, although it is meant for the user's wishes. Harmless.
- Not run on Opus or in a long conversation yet.

# Quality of the summaries (0.17.0)

A fork compared the three sections of the builds of 0.15.0 to 0.16.0 with their originals, and earlier sections with the user's
messages only. Nothing serious was lost. The summaries did not always name what was not tested, and one listed an agent's proposal as
the user's decision, so the prompts now say so. Not measured yet whether that helps.

- Full supercompaction on Claude Bridge with Haiku, in a session with sections compacted before and an empty message as from
  `pi-retry`: the check read 82k tokens from cache and sent under 3k. Not run on Opus.
- Pi refuses to compact about 20k tokens or less ("session too small"). The check of the summary is wasted then.
- Known and left: on Pi's own Anthropic provider, a side call replaces the thread state of the session, so the next turn sends all
  messages again. According to `neon`, from reading the code, the prompt cache still hits.

# Fix: side conversations missed the prompt cache

Status: released in pi-supercompact 0.15.1.

- In the user's long session, six calls sent the whole conversation again, the last four ~400k tokens each. That used up the
  5-hour quota.
- Cause: side conversations were built from the session, which does not show what other extensions change. `pi-retry` had
  started a turn with an empty message that it keeps from the model, so from there on the history differed. A system prompt that
  an extension forces had the same effect.
- Now they continue from the last request as it was sent (`src/last-request.ts`). After `/reload`, `/tree`, a compaction or an
  edit there is none, and the session is used, without empty messages. Another extension's changes can then still cause a miss.
- Checked on Claude Bridge with Haiku: an empty message as from `pi-retry`, a forced prompt, `/reload`, a second section, and a
  section picked during a run. Every call read nearly everything from cache; the old version did not.
- No stop at runtime after an expensive miss: the user does not want safeguards in every use. `AGENTS.md` of the package asks
  for a look at the cost in real runs.
