# Require tenter v0.7.0 for its hardened confinement

`go.mod` now requires `github.com/Knatte18/tenter` v0.7.0 in place of v0.6.0, and `go.sum` carries the new module hashes.
The bump is meant to bring in tenter's harden-confinement change (tenter 9dd6a60);
that v0.7.0 holds that commit is unchecked here, so the reviewer should confirm it from the tag's release notes.
The diff touches no other file.

## What the new tenter changes for lym

- A grant that reaches the approval store's lock file refuses the start with exit code 125 on any access, so a read grant on the home directory is refused.
- The store's lock moves from `approved/.lock` to `approved.lock` beside it.
  A tenter binary from before the bump and one from after it do not exclude each other,
  so every tented machine has to move to the new build at once.
- A grant whose path goes through a link inside a directory that a write or socket grant covers is refused.
- Go API, additions only: `Rule` gains `NoLinks` and `Identity`, `PathGrant` gains `Identity`,
  `tenter.FileIdentity` is exported, and `ReadOnlyPlan` gains `SkippedByType`.

## Design decisions

- `internal/tenting/agentpolicy/grants.yaml` is unchanged.
  Read by hand, it holds no grant on the home directory or on tenter's state directory.
  Its link-bearing grants (`~/.local/bin`, `~/.local/share/claude`) are exec grants under no write grant,
  so neither new refusal should apply.
- The bump alone adds no code that uses the new API.

## To check by hand

- Run the agent policy's parity test against tenter's `cli/testdata/lym-agent/grants.yaml` at v0.7.0 and confirm `grants.yaml` still matches it.
  Not run here; the diff changes no policy file, so a mismatch would need a policy edit.
- Run the escape tests to confirm that the home-directory and link refusals do not fire on the agent policy.
  Not run here; the by-hand read of `grants.yaml` above is the only evidence so far.
- Roll the new tenter build out to every tented machine in one step because of the moved lock.

## Merge danger

**Door:** two-way
**Blast radius:** tenting
