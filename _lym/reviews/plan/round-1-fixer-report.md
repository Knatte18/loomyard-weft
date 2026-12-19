---
dispositions:
  - id: F1
    disposition: fixed-differently
    reason: "Card 11 gained the fold-or-delete step, with a wider search than the one proposed: the proposed grep misses files that reach the fake through execHook or through another file's helper, and its file list was wrong in both directions. A test whose rule no row or flow holds is moved into a family test, not only one that pins a call sequence. Tier0 tests that drive no fake and are no table of a pure function (lock, state and config tests among them) are not placed by the finding's fix or by D5; see Open for the parent below."
  - id: F2
    disposition: fixed-differently
    reason: "Both proposed sentences are false against the code: a test is listed under no coverage for reasons other than failure (internal/testcover/verdict.go, notJudgedReason), and the Removable set assumes every other test is kept, so it cannot vouch for the deletions cards 11 and 19 make outside it. The cards now act on the listed reason and rest the other deletions on the named row or subtest."
  - id: F3
    disposition: fixed
  - id: F4
    disposition: fixed
  - id: F5
    disposition: fixed
  - id: F6
    disposition: fixed-differently
    reason: "scrubProbeEnv still moves to the rig: newColdScratchEngine, which moves there, reads it (ensuresession_integration_test.go:35-63). attachedSession still moves: it is the return type of attachOneClientPerSession, which several files call. Card 6 now says why. The proposed single sentence for both pty files is not used: each file needs its own line stating its tier, so card 6 has one untagged line per file, which says it means the test tier and not the build constraint."
  - id: F7
    disposition: fixed
  - id: F8
    disposition: fixed
  - id: F9
    disposition: fixed
---

# Fixer report, plan round 1

## Changes

- `00-overview.md`: family map takes `TestListSessions_RealTmux` into family 2; opening paragraph, card 11 index line and tier0 budget line follow card 11.
- `01`: the window-target subtest asserts only the call pair and the nil-state row, and ignores `AddStrand`'s error.
  Unverified in F9: whether the add errors there; the subtest depends on neither outcome.
- `06`: one tier line per pty file, telling the test tier apart from the build constraint, and why `scrubProbeEnv` and `attachedSession` move.
- `07` to `10`: every top-level test of every deleted file listed with its destination; card 8 places `TestListSessions_RealTmux` on a key of its own.
- `11`: new step 4 (delete or fold the fake-tmux tests, each moved subtest red-checked), steps renumbered, the second-run check and proof rewritten,
  and the citation grep widened to the kept test files.
- `12`: `titlePrimeName` and its rows removed.
- `13`: validator rows assert refused or allowed, one defect per refusal row, with `Loosened-Check:` trailers.
  Read for F4: each check of the three validators returns on its own, so a one-defect row turns to allowed once its check is gone.
- `14`: `pwshBinaryPath`'s comment citing `smoke_proctree_test.go` is rewritten.
- `16`: orphan steps in the test's order.
- `19`: the second-run check and proof rewritten, and the citation grep widened to the kept test files.

No tests were added or changed in this round, so nothing was red-checked and no gate ran.

## Self-check

- fix-consistency, MEDIUM, `agentname`/`shell` deletion still gated for non-fake tests: fixed.
- fix-consistency, LOW, proof sentence does not cover step 4: fixed.
- fix-consistency, LOW, overview opening paragraph stale: fixed.
- fix-consistency, LOW, `windowsize_test.go` listed as holding tests: fixed.
- fix-consistency, LOW, card 6 "them" lost its antecedent: fixed.
- fix-affected-set, BLOCKING, search misses four files: fixed.
- fix-affected-set, MEDIUM, step 4 does not say whether non-fake tests are covered: fixed; the step covers fake-driven tests only.
- fix-proposal, MEDIUM, no coverage is not only failure: fixed (merged with fix-claims).
- fix-proposal, MEDIUM, `Removable` proves nothing about the combined cut: fixed (merged with fix-claims and fix-consistency).
- fix-proposal, LOW, `pwshBinaryPath` does not move: fixed.
- fix-claims, MEDIUM, search misses four files: fixed.
- fix-claims, MEDIUM, no-coverage reasons: fixed.
- fix-claims, MEDIUM, proof sentence: fixed.
- fix-claims, LOW, "card 19 only deletes tier0 tests": fixed.
- fix-claims, LOW, family map does not place most folded tests: fixed.

## Open for the parent

The decision record's acceptance criterion limits tier0 test functions to the family tests, the kept tier0 tests, the D2 and D3 tables,
existing tables of pure functions and the source-scanning tests.
reedengine also holds tier0 tests that are none of these and drive no fake tmux, such as lock, state and config tests.
D5 and D7 decide nothing for them, and no card folds or deletes them.
Closing this takes either a recorded entry that admits them, or one that says which test each folds into.

## Disputed

None.

## Deferred

None.

## Handed to the parent

None.

## Rulings

None.
