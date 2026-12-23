```yaml
lens: code-scope
outcome: reported
```

Task: trace each change in the diff to the board entry's goal points (lens code-scope). The record has no `Added after Discussion` entries, so the goal points under `## Expected` are the only decisions.

**Decisions**
- G1: Weaver's re-entry accepts cards added after the recorded batches, keeps every done batch and batches the new cards.
- G2: a change to a card of a done batch is still refused.
- G3: webster's rule is used through one shared function, not a second copy.
- G4: until G1 to G3 hold, refuse the plan amendment before a plan review is spent on it.

**Changes and what they trace to**

| # | Change | Traces to |
|---|---|---|
| C1 | `runplan.KeepBegunBatches` added (`internal/runplan/partition.go:68`) | G3 |
| C2 | Webster's `rebaselineBatches` calls it and its inline copy is gone (`internal/websterengine/rebaseline.go:164`) | G3; same problem text and way forward |
| C3 | Weaver's `keepBegunBatches`, called from `reenter` (`internal/weaverengine/resume.go:408`, `:462`) | G1, G3 |
| C4 | The same call in `resumeAttempts` (`resume.go:125`) | G1. This is a new call of the row over an in-flight attempt, and it hit the same `MapPartition` refusal. |
| C5 | A verify stop is cleared when the plan holds an unbuilt card (`resume.go:417`) | G1. Without it, added cards after "all cards done" would never be built. This is the case under `## Seen`. |
| C6 | `checkDoneCardsUnedited` split out of `adoptPlan` and called in `reenter` (`run.go:394`, `resume.go`) | G2. The re-entry's restamp otherwise adopts an edit to a done card unseen. |
| C7 | The needs-parent return moved below the card-hash refresh (`resume.go`, `reenter`) | Forced by C6. A stale hash would make an accepted edit read as an edit to built work at a later re-entry. |
| C8 | `reentryWayForward` removed; `checkStoppedBatch` uses `partitionWayForward` | Forced by C3, which removed the constant's main use |
| C9 | A card no batch has begun may be removed or reordered; a begun card that depends on a later-running card is refused | G3. Both are part of webster's rule. The change description states both. |
| C10 | Comments in `doc.go`, `state.go`, `resume.go` | Forced by C3, C5 and C6 |
| C11 | Table rows in `reentry_test.go`; added card in the in-flight case of `resume_test.go` | Forced by C3 to C6 and C9 |

**Decisions and what builds them**
- G1: C3, C4, C5.
- G2: C6, plus the card-set refusal in C1.
- G3: C1, C2, C3.
- G4: no change builds it, and none is needed. The entry makes it conditional ("Until that holds"), and G1 to G3 land in this diff. The change description says so.

I also checked whether the dependency refusal in C9 could defeat G1 for an ordinary added card. It cannot: `buildCardGraph` only makes a card depend on lower-numbered cards. A card added after the last recorded one is therefore never a dependency of a kept batch.

**Findings:** none. Every change traces to a goal point or is forced by one that does, and no goal point is left unbuilt.

**Tool calls (1)**
- `internal/batcher/dag.go:175-300` with `DependencyEdge` and `DeclaresDependency` in `internal/planparser`: my context held `UnmetDependency` but not `buildCardGraph`, which decides whether an added card can trip the new refusal.

No throwaway repository created.
