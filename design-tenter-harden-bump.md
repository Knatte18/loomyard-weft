# Require tenter's harden-confinement release and keep the agent policy in parity

`tenter-harden-bump` · Task · enhancement, shuttle · running · Code-Burler-Review

## Seen

tenter's harden-confinement (tenter 9dd6a60, with 41db1b0 and d168f1d after it) is in no tag yet; lym's `go.mod` requires tenter v0.6.0, which predates it.
ten:orch reports what it changes for lym:

1. A grant that reaches the approval store's lock file refuses the start with 125, on any access, so a read grant on the home directory is refused.
2. The store's lock moved from `approved/.lock` to `approved.lock` beside it, so tenter binaries from before and after do not exclude each other.
3. A grant whose path goes through a link inside a directory a write or socket grant covers is refused.
4. Go API: `Rule` gains `NoLinks` and `Identity`, `PathGrant` gains `Identity`, `tenter.FileIdentity` is exported, `ReadOnlyPlan` gains `SkippedByType`; nothing is removed.

A read of `internal/tenting/agentpolicy/grants.yaml` on 2026-12-14 finds no grant on the home directory or on tenter's state directory,
and its link-bearing grants (`~/.local/bin`, `~/.local/share/claude`) are exec grants under no write grant.

## Change

Once tenter tags a release holding 9dd6a60, require it in `go.mod`,
bring the agent policy's parity with tenter's `cli/testdata/lym-agent/grants.yaml` at that version,
and confirm points 1 and 3 through the parity and escape tests rather than by reading.
The release notes name the second point: every tented machine moves to the new tenter build at once.
