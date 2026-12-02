---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
  - id: F3
    disposition: disputed
    ground: premise false
    rebuttal: "A held parent skips the gate on every queued path, not only the leads path. Finalize's unlocked merge returns at once when the parent holds the task's work, and under the lock actOnOutcome answers queueHeld for a held parent before it reads the queue entry's outcome, so a failed outcome never sends a held run to mergeAndGate; queueHeld goes straight to landHeld. A hand squash of the task before the gate pass therefore runs no gate, and the card's original order (halt, then squash, then a resume through landHeld) is the only order the criterion's squash-naming row can take on a queued landing. keepOutOfBatches, which the fix leans on, runs only on the fixer and fix-review paths. The row is restored to the card's original text, its reason now citing both held checks."
    evidence:
      - internal/landingshed/finalize_queue.go:104
      - internal/landingshed/finalize_queue.go:108
      - internal/landingshed/finalize_queue.go:112
      - internal/landingshed/finalize.go:446
      - internal/landingshed/finalize.go:450
      - internal/landingshed/finalize.go:578
      - internal/landingshed/finalize.go:1420
      - internal/landingshed/finalize.go:1510
  - id: F4
    disposition: ruling
    reason: "The parent recorded the added entry \"Protected-branch refusal is out of scope for the index row\" (choice b): the protected-refusal row is cut from TestFinalize_IndexRowOverRealParents and card 7 states the accepted gap; no re-settle step is built."
  - id: F5
    disposition: fixed
  - id: F6
    disposition: fixed-differently
    reason: "The proposed cut at base fails when base is off the parent's first-parent chain, as after a --no-ff merge whose second parent is keptTip: the list then never cuts and the IsAncestor walk runs over the whole history. The list instead ends, inclusive, at the first first-parent commit base reaches. Log has no stop-at-commit field (internal/gitrepo/historyreads.go:118), so the card now bounds only the git processes and says the in-process read still walks the history."
  - id: F7
    disposition: fixed
  - id: F8
    disposition: fixed
  - id: F9
    disposition: fixed
  - id: F10
    disposition: fixed
---

# Plan round 1 — fixer report

## Changes

- **F1** (card 3): replaced the Create line `TestParentAsks_KeptCopiesHelper` with `TestParentAsks_KeptCopiesAcrossProcesses`, a tier1 test in a new `parentreview_integration_test.go`. Added `internal/burlerengine#TestMain` under **Edit:**. When the test's environment variable is set, `TestMain` expires the named anchor's latest ask through `ExpireParentAsk` and exits without running tests. The two-process row moved onto the new test. The in-process rows stay in the tier0 `TestParentAsks_KeptCopies`, now estimated at about 0.1 s. The overview's budget line now reads card 3 at 0.1 s and a total of about 1.3 s.
- **F2** (card 7): added `internal/testkit/envkit#nilLegal` under **Edit:**. The Intent and the ImpactSummary now say that it gains `Landing.FindLanding`, `Landing.CommitTime` and `Landing.IndexRowBase`.
- **F3** (card 7): the review's rewrite was applied and then reverted after the self-check, so the row keeps the card's original order. Its parenthetical now names both held checks that skip the gate. See Disputed.
- **F5** (card 3): `keepParentAsks` copies a done ask's report only while the live report exists. A done ask whose live report is absent keeps the standing copy, and the update goes on. A live report that exists but cannot be read still fails the update, and so does a failed copy write. The card names the shedadapters row and the burlerengine gate row on dropped reports as unchanged. The ImpactSummary's "no caller changes" claim now gives its reason and names the `TestMain` change.
- **F6** (card 6): `FindLanding` walks one bounded list. The list holds the first-parent commits newest first, down to and including the first commit that base reaches. Both the ancestry rule and the squash fallback walk this list oldest first, and the fallback skips the boundary commit. The ancestry rule stays first. Fixed differently; see the frontmatter reason.
- **F7** (card 9): moved `internal/reportcli/doc.go` from **Uses:** to **Edit:**. Its verb list adds `lym report landed [--slug <slug>] [--tag <tag>] [--extract <dir>]`.
- **F8** (card 1): added **Extends:** `docs/overview.md`. The overview gains a `_lym/kept/` row in its artifacts table, and its exclude passage names the kept `.tmp-*` exclude line.
- **F9** (cards 1 and 2): moved `internal/shedrun/doc.go` from **Uses:** to **Edit:** in both cards. Card 1's doc line names the kept directory, and card 2's names the landing record and the index row. Card 2 gained an **ImpactSummary:**.
- **F10** (card 5): the `TestClient_Calls` bullet now ends "Adds under 0.05 s to a tier0 run."

`lym loom validate-plan` answers `ok: true` after every change. No test was added or changed in code, so there was no red-check.

## Self-check

- fix-consistency: no findings.
- fix-affected-set: no findings (F7, F8 and F9 left unchecked by the lens).
- fix-claims, BLOCKING, the F3 row runs no gate, since `actOnOutcome` answers `queueHeld` before reading the outcome: fixed. The row went back to the card's original order, and F3 is disputed.
- fix-claims, MEDIUM, the F6 bound: `Log` cannot stop at a commit, and base may sit off the first-parent chain. Fixed (merged with the fix-proposal finding below).
- fix-proposal, MEDIUM, the F6 cut at base never matches after a `--no-ff` landing. Fixed as the lens proposed: the list ends at the first commit base reaches, and the card's cost claim now covers only the git processes.

## Disputed

- **F3**, premise false. The review says a held parent skips the gate only on the leads path. The code disproves it:
  - `mergeUnlocked` returns when the parent holds the work (`internal/landingshed/finalize.go:446-452`).
  - `actOnOutcome` answers `queueHeld` for a held parent before its outcome switch (`internal/landingshed/finalize_queue.go:104-113`).
  - `queueHeld` goes to `landHeld` (`internal/landingshed/finalize.go:578-579`).
  - `keepOutOfBatches` runs only on the fixer and fix-review paths (`finalize.go:1420`, `:1510`).

  So a squash made before the gate pass runs no gate, and the card's original order is the reachable one. The 2026-11-26 added entry states its criterion in the order squash, halt, resume. The card keeps the halt-first order, and the parent may want to record that reading.

## Deferred

None.

## Rulings

- **F4**: the parent's added entry "Protected-branch refusal is out of scope for the index row" asks to drop D5's protected-branch criterion, cut the protected-refusal row from `TestFinalize_IndexRowOverRealParents` and build no re-settle step. Carried out in card 7: the row is cut, and the Intent says that a later protected refusal leaves the row naming the discarded local merge, as the entry accepts. No message was sent to the parent.
