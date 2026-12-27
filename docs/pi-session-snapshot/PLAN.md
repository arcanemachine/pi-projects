# Agent-operated session snapshots

## Status

Completed. The agent snapshot tools shipped in `0.2.0` (`v0.2.0`), the restore-sequencing correction in `0.2.1` (`v0.2.1`), and the star-range peer dependency update in `0.2.2` (`v0.2.2`). The original feature, corrective verification, independent review, user acceptance, local release, and superproject integration are finished. Current behavior and usage live in the package `README.md`, `AGENTS.md`, and `CHANGELOG.md`.

## Decisions still in force

- Agent save and restore remain separate, independently authorized tools, denied by default, configured through the `pi-session-snapshot` settings namespace, with process-local `/snapshot agent` overrides.
- Restore always forks a fresh session, ends the originating run at the first safe tool boundary, and supports at most one pending save with one dependent same-name restore.
- A supplied prompt is delivered exactly once as literal text; no prompt leaves the restored session idle.
- The restored session records a persistent user-only entry excluded from model context and does not start a run.
- No agent list/delete tools, custom startup flags, package-owned config file, or hidden continuation guidance are included.

## Deferred ideas

The user may later want configurable agent-facing visibility and private continuation guidance explaining that a snapshot was restored. A later explicit promotion must settle visibility, defaults, guidance wording, and interaction with literal continuation prompts.
