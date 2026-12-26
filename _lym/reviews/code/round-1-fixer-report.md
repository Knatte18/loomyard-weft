---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed
  - id: F4
    disposition: fixed
  - id: F5
    disposition: fixed-differently
    reason: "The added sentence says the allowlist names each file of the third kind, and the bound after it also says the list leaves `hubworkspace_write.go` out, since the proposed two sentences alone would read as if that file were listed."
  - id: F6
    disposition: fixed
  - id: F7
    disposition: fixed
  - id: F8
    disposition: fixed
  - id: F9
    disposition: fixed
---

# Code review, round 1: fixer report

## What changed

- F1: `pattern/PATTERN-daemon-wakeups.md` no longer exempts shuttle's `Wait` and `lym orch watch` from the backoff rule, and `_lym/landing/summary.md` lists the gap under the unsettled differences.
  The premise the review marked unverified holds: `Engine.Status` in `internal/reedengine/lifecycle.go` lists panes and windows through tmux.
- F2: `pattern/PATTERN-peer-join.md` has the four introduction rules and the SSH socket rule again.
- F3: the unbounded-wait bound no longer lists files; the change description follows.
- F4: the eleven `PATTERN.md` entries carry `(test)`.
- F5 (fixed differently): `pattern/PATTERN-fabric-boundary.md` names `destructiveGuardAllowlist` and the `os.Root` removal it does not see.
- F6: rows for `agentconfig`, `reviewbudget` and `consoletitle` in `pattern/PATTERN-leaf-packages.md`.
- F7: the push bullet limits the local-tag clause to archive tags.
- F8: the two test-speed sentences are spelled out.
- F9: `checkBackgrounds` reports an unreadable background file as `unreadable-background`. No test was added or changed, so there is no red-check.
- The sizes in the change description are measured again after the edits, and it mentions the new markers.

Each commit passed `lym gate test --guards`, with `./internal/pattern` as target for the Go file.

## Self-check

- fix-code-correctness, LOW, the header of `internal/pattern/check_test.go` claimed one case per finding kind: fixed.
- fix-proposal, LOW, `PATTERN-test-stand-ins` was marked `(test)` while its background said review alone holds it: fixed with my own change, the `Enforcement` section now says what the contract tests hold.
- fix-code-consistency, LOW, `lenses` and `gopanic` had lost the reason for their import cap, as the three packages of F6 had: fixed, two more table rows.

## Disputed

## Deferred

## Handed to the parent

## Rulings
