# How a README of ours looks

For someone who finds the project on GitHub or npm. In a minute they should know what it does, whether they want it, and how to start.
It is not the full documentation. To rewrite one, follow `readme-rewrite.md`.

## Order

Use these headings. Leave out a part that has nothing worth saying.

1. **Title and logo**, then without a heading: one sentence on what it is (with a link to Pi, for an extension), and one or two more on
   why someone would want it, and how it differs from what Pi can already do. Then the line that links to the other extensions.
2. **Features:** up to six short bullets, each something the user can now do. No settings, parameters or internals.
3. **Installation:** one command, and for an extension `/reload`. Requirements in one line.
4. **Quick start:** the shortest way to see it work, without settings. What to type, and what happens.
5. **Usage:** the few things people do with it, each under a subheading that names the task. An example before the explanation.
6. **Configuration:** one example to copy, then the settings that most people touch, one line each. Link to the reference, if there
   is one. Without settings, leave this part out, and put the link at the end of the usage.
7. **Privacy:** only if something is sent to others. What goes to whom.
8. **Limitations:** only what would surprise someone. First the price of using it: what costs more, gets slower or can be missed. Then
   what it does to their files and sessions, and when it stops.

No license section: GitHub and npm show the license themselves. No development section: that is in `AGENTS.md`.

## Writing

- Short, natural sentences and common words, for a reader who has never seen the project. Explain a term when it first appears, and everything
  that an example shows, such as a flag.
- Say what the user does and sees, not how it works inside. What only the model uses, such as the parameters of a tool, is not for the
  README.
- One fact per sentence or bullet, one idea per paragraph. Leave the smaller fact out instead of packing it in with brackets, slashes and
  semicolons.
- Say each thing once, where the reader needs it: a setting's side effect goes beside the setting.
- After a limit, an error or a refusal, say what happens then. Where something can be changed or left, say how to get back.
- Be exact about what only asks the agent and what really prevents something.
- No history, no sales talk, no rare cases, no em dashes.
- At most 700 words. Shorter is fine.

Details that people really look up, such as every command, option and limit, go into `docs/reference.md` of the package. It is not for
a short README, and not a place for everything that was cut. Link to it with its full GitHub address, and add `docs` to `files` in
`package.json`. The README then shows only the commands that people use, without a table of all.

## Before it is done

- Try every command and example that needs no real model, as it is written and in that order.
- Check every claim against the code, not against the old README.
- Check the links into the README, including those in the code.
- Let someone who has never seen the project read only the README, and say what they had to read twice and what they missed.
