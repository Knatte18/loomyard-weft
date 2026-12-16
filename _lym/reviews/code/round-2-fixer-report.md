---
dispositions:
  - id: F24
    disposition: fixed
  - id: F25
    disposition: fixed
  - id: F26
    disposition: fixed
---

## Changes

- **F24** (commit `43c5a4a13`): `internal/samplerengine/config.go` declares the exported `LandKey` constant beside `configModule`.
  The `Categories` entry of `ConfigSpec` uses it, and the `yaml:"land"` tag stays.
  `samplerSettingLookup` in `internal/loomcli/samplerwiring.go` compares `key == samplerengine.LandKey`.
  Gate: `lym gate test --guards ./internal/samplerengine ./internal/loomcli` passed in tier0, the guard tiers and tier1.
- **F25** (commit `9bd7a2fd5`): `TestStanding_Stands` is gone from `internal/reviewtask/head_test.go`; `scriptedHeads` stays.
  `TestFile` in `internal/reviewtask/file_integration_test.go` now drives `Standing.Stands` through `reviewtask.HubStanding(h.Location)` over the real origin read,
  with only `Heads` scripted (1 open, 2 closed, 3 merged).
  Its rows are `(hanf/login, 2)`, `(feature/absent, 0..4)`, and an unreadable-origin row on a second `hubforge.CopyHub` whose prime's origin URL is set to a missing path.
  The unverified fact held: the real origin read returns an error for a missing origin, so the row stays and no Loosened-Check is needed.
  Red-check: `TestFile` at tier1 with `Stands` broken (`head.State == StateOpen` changed to `head.State != StateMerged`) failed on
  `AGoneBranchWhosePullRequestClosed` and `AnUnreadablePullRequestIsNoAnswer`; the line was restored and `git diff` was empty.
  Gate: `lym gate test --tier 1 ./internal/reviewtask -- -run TestFile` passed after the change.
- **F26**: the second bullet of the Merge danger section of `_lym/landing/summary.md` now states the removal as an ordinary orphan pair:
  owner archive tags of its code and records tips with the uncommitted files committed onto them, and a push of its records branch under the author's records-branch name.
  `lym loom validate-description` returned `ok: true`.

## Self-check

- fix-code-correctness: no findings.
- fix-code-consistency: no findings.
- fix-proposal: no findings.

## Disputed

None.

## Deferred

None.
`F27` is a `decision`-class finding held by the parent and is left out.

## Rulings

None reached this round.
