# pi-handoff

## Next

Try `/handoff` on a real, long session. Everything so far ran on short practice sessions. Check that:

- the old session's first answer reuses the prompt cache: `details.usage` of the `handoff` result shows mostly `cacheRead`
- the new session is back on the inter-agent bus under the same name
- nothing important was lost, and the exchange stays at about two round trips

The user has told `practorium-leader` about it, and it was running on 2026-12-28. Get the result from the user or from that session.

## Status

`0.2.0` is released. Usage is in the package `README.md`.

## Decisions in force

- The exchange between the two sessions is the feature. The process stays loose and agent-driven; the tool enforces only what must happen, such as the read-back.
- The package is self-contained and knows nothing of other extensions. The old session passes on slash commands instead, such as rejoining the bus.
- The new session gets the same setup and permissions as the old one, unless the user says otherwise.
- An agent can start a handoff itself only with `--handoff-allow`.
- The guidance has to work for weaker models: check prompt changes on DeepSeek Flash with `scripts/live.mjs`.

## Ideas, not planned

- Start a handoff automatically at a context threshold.
