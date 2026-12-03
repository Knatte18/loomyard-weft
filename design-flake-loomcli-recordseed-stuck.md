# Flaky: loomcli RecordSeedStuck resume runs Discussion (Tapestry)

`flake-loomcli-recordseed-stuck` · Task · bug, loom

Depends on: [`cold-fixer-comment-lint-blind`](design-cold-fixer-comment-lint-blind.md)

## Seen (2026-12-03, landing gate of seedchild-named-module-overrides)

`internal/loomcli` `TestRecordSeedStuck_ResumeRunsDiscussion/Tapestry` failed, then passed on a second run of the same head.

## Idea

Find the timing the subtest depends on and make it deterministic.
