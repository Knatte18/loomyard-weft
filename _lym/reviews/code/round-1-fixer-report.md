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
---

## Changes

- F1: `internal/farmwire/doc.go:114` now says the server drains "for a server of another handshake version or of more slots". Commit 6e4ee2acd.
- F2: `internal/farmserve/serve.go:316` says the same in the `draining` field doc. Commit 080224d42.
- F3: `docs/overview.md:1097` says `gate.farm.slots` is the run slot count a start passes the server and that a running server keeps the larger count, keeping the 0 clause.
  `FarmSlotsKey` in `internal/gateslot/keynames.go` was reworded to match.
  Commit 47a0ca57a.
- F4: `_lym/landing/summary.md` Blast radius changed from `farm` to `gate`; `lym loom validate-description` reports ok.
  The file sits under `_lym`, so it carries no commit.
- Self-check follow-ups, same premise as F1/F2/F3 at sites the review did not name:
  - `drainRefusal` in `internal/farmserve/scheduler.go:79` now reads "another handshake version or of more slots" (commit 6ec8de9c0, F1/F2).
  - The `slots:` comment in `internal/gateslot/template.yaml:88` now describes the key as the count a start names and says a running server keeps the larger count (commit eb0e2df4c, F3).
- No test added or changed, so no red-check applies.
- Checks: `lym loom lint-comments` ok, `lym gate test ./internal/farmserve ./internal/gateslot` tier0 passed 571, failed 0.

## Disputed

None.

## Deferred

None.

## Self-check

- fix-code-correctness: no report findings (reported, no findings).
- fix-proposal: no findings.
- fix-consistency, LOW: `scheduler.go:79` `drainRefusal` stale — fixed as proposed.
- fix-consistency, LOW: `template.yaml:88` `slots:` comment stale — fixed as proposed.
- fix-affected-set, LOW: `scheduler.go:79` `drainRefusal` stale — duplicate of the fix-consistency finding, fixed.

## Rulings

None.
