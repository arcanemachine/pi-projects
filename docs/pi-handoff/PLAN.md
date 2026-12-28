# pi-handoff

## Next

Keep using it on real, long sessions, and fix only what gets in the way. The first real handoff (`practorium-leader`, 2026-12-28) worked: one request, one reply, finish, and the bus name carried over. The old session corrected the new one on two points.

Still to check:

- the old session's first answer reuses the prompt cache in a long session: `details.usage` of the `handoff` result shows mostly `cacheRead`
- whether anything important was missed, which only shows up later

Seen once, harmless: the inter-agent "Connected to inter-agent message bus" line reached the new session a second time, as a user message during onboarding.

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
