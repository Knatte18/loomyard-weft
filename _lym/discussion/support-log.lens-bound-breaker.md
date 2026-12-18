```yaml
lens: bound-breaker
outcome: reported
```

Bound-breaker lens: attack each claim, bound and guarantee in the decision record and support log.

**Findings**

1. **MEDIUM** (D7, Open risks): the "before" figure in D7, "the package's stored baseline at the merge base", cannot be retrieved.
   - Evidence: `package-baselines.json` is one rolling file in the Bolt's untracked `.lym/gate/`. `internal/gateslot/baseline.go` defines `TierBaseline` as "the least one package cost in the measured runs of one tier". It is not versioned per commit, so no value exists "at the merge base".
   - Counterexample: `git-lookups-in-process` lands after a part's merge base and before that part measures. Its Finalize lowers the shared baseline for all seven packages. The part then reads a lower "before" figure, so its fall looks smaller and may miss the D7 target through no fault of its own. The Open-risks line says the merge-base figure "absorbs that", which is false.
   - Fix: record the before figure when the part starts, or measure the merge base in the part's own run.

2. **MEDIUM** (D2 combined with D3): neither decision says whether a one-repository base may also declare a second clone.
   - Today `CloneSecond` of a one-repository hub is a one-URL clone that joins the origin's board.
   - D3's fold puts the second board on "that pushed tip". On a one-repository base that tip lives under `refs/lym/`, not `refs/heads/`.
   - Fix: either refuse the combination, or state that D3's catch-up follows the board's namespaced upstream as D2's does.

3. **LOW** (D2 rationale, support log turn 1): "one-repository hubs are built per test today, at 16 call sites… four of them behind one fabricengine helper" is wrong on both counts.
   - The 16 came from one grep that counted `NewOneRepoHub(` and `CloneSecond(` together, so it is not one-repository sites alone.
   - The four are uses of `newBroadOneRepoHub`, which is a single call site.

4. **LOW** (D2): the record says the current fold "pushes `refs/heads/&lt;branch&gt;`" but leaves out how much damage that does on a one-repository copy.
   - `commitRelocatedBinding` runs `git push --force origin HEAD`. An explicit refspec on the command line overrides `remote.origin.push`, the namespaced refspec that `fabricengine/recordslayout.go` reads.
   - So on a one-repository copy the fold would force the board commit onto origin's code branch of the same name. Pinning that consequence makes D2's change mandatory rather than optional.

5. **LOW** (D2): adding a one-repository mark to `Shape` means `Shape.name()`, which is the template-slot key, must include it.
   - Otherwise `{Anchor:"."}` and the new one-repository `.` shape share a key, and `slotFor` fails with "two different registrations share the key".
   - The decision states no rule that keeps the two keys distinct.

**Claims attacked**
- D1, "battencli and loomcli already rely on registrations": held.
- D2, "a one-repository clone writes the warp binding": held (`CloneFacts.binding`).
- D2, "the template check reads `refs/heads` and the board lives under `refs/lym/`": held, and worse than stated (finding 4).
- D2, the 16 call sites: broken (finding 3).
- D2, adding a shape to `Shapes()` breaks no existing caller: held, since nothing outside `template.go` calls `Shapes()`.
- D2, slot keys stay unique: unbounded (finding 5).
- D3, two folds would race on one branch, and fetching then resetting the second board fixes it: held for two-origin hubs, unbounded for one-repository hubs (finding 2).
- D3, the second clone is a `CloneAndWire`, never a copy: held against `PATTERN-test-isolation`.
- D5, "a copy costs about seven processes": held, from the study.
- D7, "processes fall at least as much as git_calls": held, since git calls are a subset of processes.
- D7, the tier 2 row reaches tier 1 tests: held, since `gate.yaml` runs tier 2 as `0-2`.
- D7, the merge-base before figure: broken (finding 1).
- D8, moving a pair into a build function keeps its call site: held. Whether the new registrations' `CopyRegistered` sites fit under `fabricengine`'s cap of 66 was not checked.
- Open risk, "adding fields to Shape and Registration breaks no compile": held for compiling, subject to finding 5.
- Q8, "no default-branch option is needed": held as a bound, since the per-test fallback stays.

**Tool calls**
- Grep for `Shapes()` callers and the `baseline.go` header: my context lacked who calls `Shapes()` and how baselines are stored.
- `refs/lym` grep across `fabriclayout` and `fabricengine`: my context lacked where the one-repository refspecs live.
- `refs/lym` file list and push/fetch grep: needed to locate the records-layout refspec code.
- `refnames.go` namespace constants and `recordslayout.go` push key: my context lacked the one-repository push refspec behaviour.
