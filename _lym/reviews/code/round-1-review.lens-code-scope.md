```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens. Trace each change in the diff to the goal points of the board entry (the record has no `Added after Discussion` entries).

**Decisions** (the decision record alone is the answer key, so these are the goal points under `## Goal`):
- **G1:** keep a stored binary while a live run uses it. The "What was seen" text also names the unlogged deletion.
- **G2:** report a vanished prebuilt binary as a failure of the gate itself, so Finalize reruns the gate and spends no fixer attempt.
- **G3:** record the head where the fixer's last turn ended and name the range up to it, or name no range on an entry that ran no fixer.
- **Added after Discussion:** none.

**Changes → decision:**
- **C1 — hold per run.** Traces to **G1**.
  - `gaterun/prebuild.go`: `prebuiltHoldSuffix`, `holdStored`, the hold calls on both `prebuildLym` paths, the `pruneStore` and `pruneUnheld` exclusive check, the `prebuiltRetention` comment.
  - Also `gaterun/doc.go` and the `PruneSparesAHeldEntry…` and `HoldStoredReportsAMissingEntry…` tests.
- **C2 — logging each pruned or kept entry** (`pruneUnheld` log lines, `doc.go` "logging each"). Traces to **G1**: the entry names "The deletion is not logged" as part of the fault it reports.
- **C3 — the prebuilt-lost line and its readers.** Traces to **G2**.
  - `gateslot/prebuiltlost.go` and the `gateslot/doc.go` line.
  - `gaterun.LostPrebuiltLine`, its emission in `RunAttempt` and `runInvocations`, the `gatecli/doc.go` lines.
  - `verifytree` `PrebuiltLost`, `Unjudged`, `UnjudgedStop`, `UnjudgedAdvice`, `prebuiltLostDetail`, and its doc and test row.
- **C4 — landing rerun and halt kind.** Traces to **G2** ("Finalize reruns the gate and spends no fixer attempt").
  - `landingshed/verifygate.go` `checkResult` rerun and `gateHaltKind`.
  - `handback.go` `HaltPrebuiltLost` and `Transient`.
  - The doc and comment edits in `doc.go`, `finalize.go` and `verifygate.go`, plus the `verifygate_test` and `handback_test` rows.
- **C5 — `detachfixer.endedUnjudged` reads the lost line.** Traces to **G2**: it is the same "failure of the gate itself" reading at the detached-run site, so no cold fixer is spent on it.
- **C6 — `fixerrun.go` `fixerEndGateHalt` comment rewording.** Forced by C3/C4: the old list of every unjudged kind would have gone stale.
- **C7 — the empty-tier check moved from `gatecli/tierrun.go` to the new `gatecli/emptytier.go`, and `tierrun.go`'s ratchet entry removed.** Forced by C3.
  - C3 adds lines to `tierrun.go`, which the file-length ratchet listed at 1064. `PATTERN-file-length` lets a listed file only shrink.
  - The move is code-identical (the removed and added hunks match), and the file now sits at 929 lines, under the cap.
  - It moves more than the minimum shrink needed, but the rule's "leaves the list at the cap" admits it. No trailer is needed.
- **C8 — `finalize.go` ratchet entry 1705 → 1701.** Forced by C9's shrink of `endSpent`, under `PATTERN-file-length`.
- **C9 — `FixerHead`.** Traces to **G3**.
  - The field in `fixerattempts.go`, the write in `fixerrun.judge`, `endSpent` naming `Baseline..FixerHead`, `rebaseAfterParentMerge` clearing it.
  - Also the `landingshed/doc.go` lines and the `finalize_gate_test` seeds and cases.

**Decision → changes:**
- **G1:** C1, C2
- **G2:** C3, C4, C5 (C6 forced)
- **G3:** C9 (C8 forced)

**Findings:** none. Every change traces to a goal point or is forced by one, and every goal point is built by at least one change.

Two notes outside this lens, for the other lenses:
- The farm trim in `internal/farmserve/trim.go` (`cacheItems` and `fileItems` over `FarmPrebuiltDirName`) still removes stored binaries and hold files without reading holds.
- `runTierCopies` (`gatecli/copies.go`) emits no lost line.

Both bear on how fully G1 and G2 are built across sites. They belong to the correctness and affected-set lenses.

Tool calls: none. I created no throwaway repositories.
