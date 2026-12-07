# Add a `driver` run profile: research with a Sonnet writer

Adds a darn-only starting profile, `driver`, for work that runs things: trials, walks and test drives against a real hub.
A trial run on `research` had a Fable writer, which is too costly and slow for driving tests.

`driver` matches `research` (report under `docs/research`, drift scope off, the same review bounds and reviewer),
except that `darn.writer` is `sonnet[medium]`.

## Design decisions

- A driver run writes its own report of what it ran and recorded.
  Analysing that report afterwards is a separate task on `research`.
- A driver run's darn writer may add, remove and push its own bench pairs on the real hub, as a research run's may.
  The role guard in `internal/fabriccli` now admits both profiles, and its refusal message names both.
- The board policy and the raddle template direct run-only work to `driver`.
  Studies, benches, spikes and driver-report analysis stay on `research`.
- The help of `board profiles`, `docs/overview.md`, the profile template's comments and the package docs describe the new profile.

## To check by hand

- The role guard is wider: a Sonnet writer on a `driver` run can create and remove bench pairs on the real hub.
  This is intended; check `benchPairProfiles` and `benchPairAdmitted` in `internal/fabriccli/roleguard.go`.
- The exploration rule in `internal/heddleengine/board-policy.md` now names trials and applies to `research` or `driver`
  tasks; check that the caps and run instructions under it suit both.
- Check that the profile list in `docs/overview.md` describes `driver` as the profile template does.

## Merge danger

**Door:** two-way
**Blast radius:** fabric
