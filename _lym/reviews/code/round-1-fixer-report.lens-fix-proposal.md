```yaml
lens: fix-proposal
outcome: reported
```

Lens fix-proposal: challenge the reviewer's proposals that the fixer carried out.

**1. BLOCKING: F3's proposal, in `internal/pairteardown/parkmark.go` `ClearParkMark` (settle only with a park clear)**

The Plan-Write settle can no longer happen in a real run, because no record holds both a park mark and a merged tip.

- In `internal/loomshed/dependencyawait.go`, `Call` runs `park()` only while `record.MergedTip == ""`.
- It then runs `unpark()`, which commits the cleared mark, before `MergeParent`.
- `MergedTip` is written only after that, and no other code writes `Parked`.
- So `settle && current.MergedTip != ""` is never reached behind the new `record.Parked == "" && committed.Parked == ""` early return.

A concrete case:

1. The run parks and its dependencies land.
2. Dependency-Await clears the mark, merges and commits the merged tip.
3. `AlignTip` or `SetAheadOf` then fails, so the run halts with an unsettled merged record and no mark.
4. The operator runs `lym loom goto --to Plan-Write`.
5. The code before this fix marked the record merged and settled. It now writes nothing, and a later Dependency-Await acts on the record again.

`_lym/discussion/decision-record.md:63` says "a goto to Plan-Write while the record holds a merged tip and is not settled also marks the record merged and settled in that hook". Given the producer's order, that sentence can only hold for a record with no mark, so F3's premise is false.

The tests agree with the defect:

- The new row "a goto to Plan-Write of a halted run with no park mark settles nothing" pins the opposite of the record.
- The older row "a goto to Plan-Write settles a merged record that is not settled" builds a state the producer never writes (`Parked` together with `MergedTip`).
- The changed docs in `gotoresume.go` and `ClearParkMark` ("a clear also marks...") describe a case that cannot occur.

F3's second point, the retry after a failed commit, is real. It needs the early return to also look at whether the committed record still holds an unsettled merged tip when `settle` is set, rather than dropping the settle-only path.

**2. LOW: F7's proposal, `ClearParkMark`'s `if !found { current = committed }`**

Restoring through the typed record drops every key the type does not declare. `committedPlanAhead` parses into `PlanAheadRecord`, and `state.writeJSONUnlocked` keeps unknown keys only from a file that already exists. The clear then commits that loss, although `UpdatePlanAhead`'s doc says undeclared keys survive a rewrite.

**3. LOW: F10's proposal, `runReader.read` swallowing `state.ErrDecode`**

The change reaches every `ReadRun` consumer, not only the cancel and the dobby view. A parked run whose committed record does not decode now reads as running and unparked. The act rule therefore no longer makes `lym batten run` (without `--resume-parked`) wait on it, and a driver can be started on it. The harm is limited because the DependencyAwait row then fails on the same record. The new `ReadRun` and `doc.go` sentences give only the cancel as the reason.

No breakage found in the other proposals carried out (F1, F4, F5, F6, F9, F11–F15).

Tool calls:
- `sed` of `internal/loomshed/dependencyawait.go`: the producer's park, merge and settle order was not in context.
- `grep` for `cancelVerdict`/`cancelAside` users and Plan-Write way forwards: other callers were not in context.
- `grep` for writers of `MergedTip`/`Parked` and settle mentions in the decision record: needed to prove no other writer exists and to find what the record says.
- `sed` of `_lym/discussion/decision-record.md` lines 60–66: the exact wording of the settle rule was not in context.
