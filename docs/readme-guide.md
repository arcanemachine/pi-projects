# How a README of ours looks

For someone who finds the project on GitHub. In a minute they should know what it does, whether they want it, and how to start.
It is not the full documentation.

## Order

Use these headings. Leave out a part that has nothing worth saying.

1. **Title and logo**, then without a heading: one sentence on what it is (with a link to Pi, for an extension), and one or two more on why someone
   would want it. Then the line that links to the other extensions.
2. **Features:** up to six short bullets, each something the user can now do.
3. **Installation:** one command, and for an extension `/reload`. Requirements in one line.
4. **Quick start:** the shortest way to see it work, without settings. What to type, and what happens.
5. **Usage:** the few things people do with it, each under a subheading that names the task. An example before the explanation.
6. **Configuration:** one example to copy, then the settings that most people touch, one line each. Link to the reference, if there
   is one.
7. **Limitations:** only what would surprise someone, above all what it does to their files, sessions and costs, and when it stops.

No license section: GitHub and npm show the license themselves. No development section: that is in `AGENTS.md`.

## Writing

- Short sentences and common words, for a reader who has never seen the project. Explain a term when it first appears.
- Say what the user does and sees, not how it works inside.
- One idea per paragraph, at most three sentences.
- A table only for things to look up, such as commands.
- Say each thing once, where the reader needs it: a setting's side effect goes beside the setting.
- No history, no sales talk, no rare cases.
- At most 700 words.

Details that someone may look up, such as every option, limit and rare case, go into `docs/reference.md` of the package, if they are
worth keeping at all.

## Before it is done

- Try every command and example as it is written, in that order.
- Check the links that point into the README, also those in the code.
- Let someone who has never seen the project read only the README, and say what they had to read twice.
