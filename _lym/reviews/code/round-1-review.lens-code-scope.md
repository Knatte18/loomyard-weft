```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens. I traced each change in the diff to the board entry's Goal and checked for unrequested or missing scope.

**Decisions** (the record has no `Added after Discussion` entries, and its `## Decisions` section is empty):
- **G1:** "When webster builds a card's gate package list from the card's files, leave out a package whose directory the card removed."

**Changes and what they trace to:**
- **C1** — `internal/planparser/targetdirs.go:101-114` and `:152-168`: `CardPackages` now builds `removedFrom` from `removedRefs` (Delete refs, Rename old sides and Move sources). It drops a directory that is in that set and fails `isDir`. Adds the helpers `removedRefs` and `isDir`. Traces to G1.
  - It treats a Rename's old side and a Move source as removals, and it works over every card passed in, not just one. Both stay inside "whose directory the card removed", and the batch gate passes several cards through the same function. Not unrequested scope.
- **C2** — `internal/planparser/targetdirs.go:91-92`: two new sentences in the `CardPackages` doc comment. Forced by C1, which changes the contract the comment states.
- **C3** — `internal/planparser/cardpackages_test.go:44-46` and `:71-80`: a `moved` helper and two rows. Forced by C1: one is the regression row, the other guards the case where the directory stays.
- **C4** — `internal/gatecli/doc.go:220`: one sentence on `--card` package selection. Forced by C1, since the `--card` description had become stale.

**Changes that build each decision:**
- **G1:** C1, with C2, C3 and C4 forced by it.

**Missed callers:** none.
- The only place that builds a card's gate package list from the plan is `gatecli` `cardPackages` (`internal/gatecli/scope.go:925-930`), and it calls `planparser.CardPackages`. The diff changes exactly that function.
- The tier-1 edited-test-file selection in `internal/gatecli/cardtiers.go:114,175` only considers packages already in that set, so it needs no change of its own.
- The other users of `CardTargetDirs` build no gate package list: batcher's `dag.go:188` and `estimate.go:368`, and `verifypackage.go:89`, which checks a card's Verify line as written.

**Findings:** none.

Tool calls: 0. I created no throwaway repository.
