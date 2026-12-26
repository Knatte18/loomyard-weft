---
dispositions:
  - id: F1
    disposition: fixed-differently
    reason: "The three missing items are added and \"alone\" is gone. The shuttle item says the pane is captured in states that need it, naming the dialog and held gate send as examples, because other per-poll paths in Wait also capture it."
  - id: F2
    disposition: fixed-differently
    reason: "The sentence in doc.go reads \"Go decisions read other options, among them:\" in place of the proposed \"may read any other option\", which would permit reading the status bar's draw-only options."
  - id: F3
    disposition: fixed-differently
    reason: "The bullet is added as proposed. The list's header also names the discovery bind test for it, since the test the header named before does not hold the listen address."
  - id: F4
    disposition: fixed-differently
    reason: "\"dials no peer over the tailnet\" is false: a farm connection or relay leg over a held link still dials it (farmAddress returns the link's address without reading the status). The text says no discovery round dials, and PATTERN-peer-join names the two exceptions. The same claim in docs/gate-farm.md and in the stale-feed log message of discovery.go is corrected too."
  - id: F5
    disposition: fixed
  - id: F6
    disposition: fixed-differently
    reason: "The sentence stands after the testmain backstop sentence, so the backstop stays with the rule it belongs to."
  - id: F7
    disposition: fixed
  - id: F8
    disposition: fixed
---

## What changed

- F1: `pattern/PATTERN-daemon-wakeups.md`, the Backoff list: the intro, the shuttle `Wait` item, a new item for dobby's loop and the discovery loop's `ssh` spawns.
- F2: `pattern/PATTERN-reed-panes.md` drops the completeness sentence; `internal/reedengine/doc.go` no longer calls its list the only options read.
- F3 (fixed differently): `pattern/PATTERN-peer-join.md`, the WSL bound gains the listen address and the test that holds it.
- F4 (fixed differently): `pattern/PATTERN-peer-join.md`, `lymnet/peerservice/doc.go`, `lymnet/peerservice/discovery.go` (comment and log message) and `docs/gate-farm.md`.
- F5: `pattern/PATTERN-config-layers.md`, the first direct-read case.
  The review left two files unverified: the reads in `internal/dobbyengine/reinterpret.go` and `internal/driftengine/askparentcarry.go` that I opened only flag or rewrite.
- F6 (fixed differently): `pattern/PATTERN-child-processes.md`.
- F7: `pattern/PATTERN-leaf-packages.md`.
- F8: `internal/shuttlecli/modelpin_test.go`, comments only.

No test was added and no assertion changed, so nothing needed a red check.
`lym gate test --guards` passed over the changed Go packages, the last time over `lymnet/peerservice` after the final comment edit.
The F1 to F8 commits of the first pass share one gate run over all the changed packages, made before any of them was committed.

## Self-check

All three forks returned a report.

- fix-code-correctness, LOW (the stale-feed log message claims no peer of the tailnet is dialled): fixed as proposed.
- fix-code-consistency, MEDIUM (farm connections and relay legs still dial under a stale status): fixed as proposed.
- fix-proposal, MEDIUM (F5: `claude.accounts` is a second retired value lym takes): disputed, premise false.
  `readMachineRetiredKeys` gets the layer's bytes from `configengine.Layers` (`internal/shuttleengine/claudeengine/accountconfig.go:99`), so it reads no layer file itself, and the sentence speaks only of such direct reads.
- fix-proposal, LOW (F6 sentence sits before the backstop sentence): fixed as proposed.
- fix-proposal, LOW (F2 "may read any other option" permits draw-only options): fixed as proposed.

## Disputed

None of the review's findings.

## Deferred

None.

## Handed to the parent

None.

## Rulings

None.
