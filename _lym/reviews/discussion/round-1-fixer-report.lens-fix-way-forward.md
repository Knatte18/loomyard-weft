```yaml
lens: fix-way-forward
outcome: reported
```

Lens: fix-way-forward. I checked whether each refusal, next step, row and test the fix added can be reached from the state it names and leads to progress. I found four findings.

1. **MEDIUM.** D7's stage path refuses a gitlink anywhere in the index, with no way forward.
   - **Changed text:** "the host copies the index, refuses when the copy holds a gitlink, runs the add against the copy, refuses and drops the copy when it then holds a gitlink".
   - **Problem:** the check covers the whole index, not just the paths being staged. So in a code store that tracks any submodule, every stage, `commit -a` and `merge-stage` from a tent is refused for good. The refusal names no way forward the tented session can take.
   - **Mismatch with D6:** D6's Decide row is narrower ("a stage whose paths to take include … an index entry of mode `160000`"). Decide's facts would allow a stage that D7 then refuses.
   - **Evidence:** this repository's index holds 0 gitlinks (`git ls-files -s | grep -c '^160000'` gives 0), so loomyard itself is not hit. Any other hub's code store with a submodule would be.

2. **MEDIUM.** D10 never says that `webster-reset` waits for its run.
   - **Changed text:** "Inside a tent that reset asks for a run of a new gated kind, `webster-reset`, carrying the batch number alone, which the host runner runs whole in the caller's worktree."
   - **Problem:** the `fabric-merge` bullet says "the verb waits for that run and prints its result". The `webster-reset` bullet says nothing like it.
   - **Why it matters:** Master's rung needs the reset finished before it re-runs the refused verb. The stencil says to "run that reset, then re-run the refused verb once", and that "A refusal of the reset … ends the run" (`contracts/stencils/webster/webster-template-master.md`, the rung for `lym webster reset --to report-head --batch <NN>`). If the reset only starts a run, Master's re-run can race it, and a host-side refusal never reaches Master.

3. **LOW.** D6's refusal in the prime points at the host shell, which a tented session cannot use.
   - **Changed text:** "the broker refuses a commit or a ref-moving reset in the prime, naming the host shell".
   - **Problem:** any tented agent in the prime that commits code is told to use the host shell, which it cannot reach. The refusal should name who acts, the operator from a host shell. As written, an agent in the prime has no step that makes progress.

4. **LOW.** D4's new `:` magic refusal falls through to a way forward that does not fit.
   - **Changed text:** "a pathspec carrying git's `:` magic" in the refused list.
   - **Problem:** D4's closing line maps any refusal it does not name to "the host shell for the rest". The useful way forward is to give the path as a plain root-relative path, which the fix never states.

Throwaway repositories created: none.

Tool calls:
- `git ls-files -s` on the worktree, plus `internal/webstercli/doc.go` lines 36–44. My context lacked whether the code store holds gitlinks, and webster reset's lock and branch preconditions.
