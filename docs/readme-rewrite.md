# Rewriting a README

For the agent that runs the work, for one README or many. `readme-guide.md` says what the result looks like.

1. **Editor:** an `editor` agent writes the README, and a reference if it needs one.
2. **Newcomer:** a `blind` agent reads only the README. It finds what is *missing*, which nobody who knows the code does.
3. **Fixes:** the same editor gets the newcomer's reply, looks up the facts in the code, and fixes what it agrees with.
4. **Editor again:** make it plain. An editor gets terse and technical with each pass, so this is a pass of its own: leave out what few
   readers need, and say the rest the way you would tell a friend. Change only facts yourself, not the wording.
5. **Fact check:** another agent, not the editor, compares every claim in the README and the reference with the code. Always after
   step 4, since a plainer sentence easily says something wrong.
6. **Finish:** apply the corrections, move facts about development that are still needed to `AGENTS.md`, and commit.

With several packages, give each editor up to three, and run two editors at a time. Take the first batch through the newcomer before you
start the others, and add what you learn to their task.

A README needs no release: it is only pushed, and npm shows it with the next version. Problems found in the project itself go to the user
as a list, checked in the code first. Don't fix them along the way.

## Task for the editor

> Rewrite the README of `<package>` in `<path>`. Follow `/workspace/projects/pi/docs/readme-guide.md`. Good examples are
> `packages/pi-web-search`, with a reference, and `packages/pi-bg-task`, without one.
>
> - Change only `README.md` and, if it needs one, `docs/reference.md` with its entry in `package.json`. Commit nothing.
> - A README that is already short and clear needs only small changes.
> - The code decides, not the old README. Check every command, setting, default and message that you mention. Try what needs no real
>   model with `/workspace/projects/pi/scripts/live-pi` (`-h`), and always stop it again. Make no calls to a real model.
> - Don't carry over words from the old README that only we understand.
>
> What a newcomer would not know, or must come away with: `<...>`
>
> Reply briefly: what you left out that someone may miss, facts about development from the old README that are in neither `AGENTS.md` nor
> `package.json`, and what is wrong or confusing in the project itself.

The line about the newcomer is worth the most. Name what they don't know ("what a role is here") and what would hurt them (costs, lost
data, no way back).

## Task for the newcomer

> You use the coding agent Pi (https://pi.dev), but have never seen `<package>`. You found it on GitHub. Read ONLY `<path>/README.md`,
> once, as you would there. Look at no code and nothing else, and change nothing.
>
> Answer from memory: what it does for you, whether you would want it, and how you would start. `<two or three questions about what
> matters most here: what it costs, what happens to your data, how to get back>`
>
> Then list, with quotes, only what matters to a user: what you had to read twice, what is unclear or sounds odd, what you would need but
> did not find, and what you would cut. Say so if there is nothing.

## Fixes after the newcomer's read

> Someone who has never seen `<package>` read your README. Here is what they said: `<the whole reply>`
>
> Fix what would help the next reader, and look up what is missing in the code. Explain in plain words instead of adding detail, and leave
> something out rather than pack it in. Say which points you left out, and why.

## Task for the fact check

> The README of `<package>` in `<path>` was rewritten for newcomers. Check every claim in it, and in `docs/reference.md` if there is one,
> against the code. Change nothing, and make no calls to a real model.
>
> Look for a false or misleading sentence, a wrong name, default or message, a broken link, and anything left out that would cost the
> user money, privacy or data. It is short on purpose: don't ask for more detail, and give no style points.
>
> Check in particular: `<what changed in steps 3 and 4, and what you are not sure of>`
>
> Reply with what should be fixed: the sentence, what is true (file and line), and the smallest fix in the words of the README. Or
> "Agreed".
