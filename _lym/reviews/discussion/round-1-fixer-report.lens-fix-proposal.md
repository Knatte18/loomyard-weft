```yaml
lens: fix-proposal
outcome: reported
```

Lens fix-proposal: I challenged the review's proposals that the fixer carried out as proposed (F1–F8 and F10–F13). I found two cases where a proposal is wrong or leaves something unstated.

**Findings**

1. **MEDIUM** — D4, the starter-owns rule from F1 ("A dobby whose worktree is not the one the record names never stops, extends or clears that reflection while that worktree exists"), and the Bound ("the starter's own dobby settles it on a later tick").
   **Summary:** If the starter's dobby stops for good while its worktree still exists, no reflection can settle or start again on that machine for the hub.
   **Case:** A beam dobby starts a reflection, then exits or crashes and does not come back, and its beam worktree stays on disk (for example a beam left idle). Every other dobby skips the step because the record names a live worktree that is not theirs. The record's deadline passes, but only the starter may clear it. `exitWorktreeGone` (`internal/dobbyengine/loop.go:722-748`) does not help, since it runs only when the worktree is gone. While the record stands, the step's "With none in flight" branch never runs, so nothing else starts and every handed-on note piles up.
   **Evidence:** The record's Open risks cover only "A machine whose dobbies are all down". This case, one dobby down while the others run, is not covered. Before the fix, any dobby cleared a record whose deadline had passed, so the proposal made this case wrong where it was right.
   **Way out:** Once the deadline has passed and the starter's dobby is not running, another dobby clears the record and keeps every note. Any agent left running is the double-filing risk already accepted.

2. **LOW** — D2, F2's sentence "The copy is a function of `internal/friction`" together with F7's "A batten per-row mark … lists the note file names already handed on, each name added right after its rename".
   **Summary:** The rename happens inside a function of a leaf package that cannot reach batten's mark, and the record never says how the mark gets each name right after its rename.
   **Evidence:** `internal/friction/leaf_enforcement_test.go:2-4` allows only the standard library plus `internal/logger`, `internal/stencil` and `internal/stencilstore`. The per-row mark lives in `battenshed` (`runMarkerSuffixes`, `internal/battenshed/rownotice.go:30-32`). To keep the "right after its rename" crash guarantee, the friction function has to take the list of names already handed on and call back after each rename. A version that copies everything and returns at the end loses that guarantee.
   **Fix:** D2 states that the `internal/friction` function takes the names to skip and reports each note it renames into place to a callback, and `Land` adds that name to the mark.

I created no throwaway repositories.

Tool calls:
- I grepped `internal/friction/leaf_enforcement_test.go` and `internal/friction/friction.go` for the package's import rule. My context did not have the friction package's import limits, which decide whether F2's copy function can write batten's mark.
