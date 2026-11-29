```yaml
lens: code-scope
outcome: reported
```

Lens: code-scope. I traced the diff to the board entry's goal points. The record has no `Added after Discussion` entries.

**Decisions (goal points under `## Goal`):**
- **G1:** a recovered stuck batch's persisted digest keeps the earlier attempt's renames. Each earlier rename whose `Old` the recovery does not list goes in ahead of the recovery's own.
  - Built by C1, C2 and C3.
- **G2:** a recoverbatch test row in which a stuck digest with one rename is recovered done with another, and the persisted digest holds both.
  - Built by C6.
- **G3:** check first whether the recovery strand is told to re-list earlier renames.
  - This is a check, not a code change. The summary records the result (`_lym/landing/summary.md:19`): the recovery prompt has no such rule, so the merge is done in Go.
  - That matches `webster-prefix-recovery.md`. Its only rename mention is a pointer to the plan overview's `## Rename mechanic` (line 27).

**Changes:**
- **C1** — `internal/runplan/state.go:169-172`, new `BatchState.EarlierRenames` field. Traces to G1.
  - It forces a different mechanism from the goal's literal "Idea", which carries the renames through the prior `bs.Digest.Renames` inside `PersistRecoveryTerminal`.
  - In `PersistRecoveryTerminal`, `bs` is the fresh recovery record that `recoverSpawn` built (`recoverbatch.go:424-445`), and that record carries no `Digest`. The literal edit would therefore merge nothing.
  - So carrying the renames on a record field is the change G1 needs, not extra scope.
- **C2** — `recoverbatch.go:273`, `:444` and `:448-471`: `recoverSpawn` fills `EarlierRenames` through the new `recordedRenames` and `mergeRenames`. Traces to G1.
  - Two parts go beyond the Idea's wording: the renames accumulate across a chain of recoveries, and a waiting digest's renames are left out.
  - Both are part of G1's "renames the first attempt made, which record-batch already applied to later cards". A chain of two recoveries would otherwise drop the first attempt's renames again.
- **C3** — `recoverbatch.go:700-702` and `:856-857`: `PersistRecoveryTerminal` merges `bs.EarlierRenames` into `digest.Renames`. Traces to G1.
  - The dedup rule (an earlier entry is dropped when the recovery lists the same old glyph) is the Idea's "whose `Old` is not already listed".
- **C4** — `internal/websterengine/doc.go:214-215`, the Digest persistence paragraph. Forced by C3: the doc describes what the persisted digest holds.
- **C5** — `webster-template-master.md:70-73`, the progress-line wording. Forced by C3.
  - The goal's Seen section names this line as saying "the batch's last recorded attempt", and C3 makes that wrong for renames.
- **C6** — `recoverbatch_test.go:892-945`, `TestRecoverBatch_DigestKeepsEarlierAttemptsRenames`. Traces to G2.
  - The "done recovery" step's persisted digest holds the earlier attempt's `stuckRename` beside its own `doneRename` (`:126`). That is the done recovery holding both renames that G2 asks for.
  - The chain also runs a stuck recovery first and re-renames the old glyph `Parse`. That extends G2 but covers C2 and C3's dedup, so it is forced, not extra scope.
- **C7** — commit `a76c410d7`, which re-breaks the comment lines of `doc.go` and `recoverbatch.go`. Forced by C3 and C4: it re-wraps the comments the first commit added and touches no other files.

**Findings:** none. Every change traces to G1 or G2, or is forced by one that does, and every goal point is built. I found no unrequested scope and no decision left unbuilt.

Tool calls:
1. `git show --stat` of both commits in the range, to confirm `a76c410d7` touches only the comments the first commit added. My context had the combined diff pieces but not the split per commit.
