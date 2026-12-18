```yaml
lens: fix-code-consistency
outcome: reported
```

Task: fix-code-consistency check of the F1–F6 change set against its siblings.

Finding sets left unchecked: none.

1. **LOW: F5's change** (the sentence added to `contracts/stencils/autonomy/autonomy-kind-intake.md`); the twin `contracts/orchrole/role-intake.md` was left as it was.
   - Its vetting bullet still says only "Tell the operator its number and that it waits".
   - It has no step for issues named only by count.
   - The same file says the report reaches the orch "as the dobby's `[dobby intake]` line through the run relay, or at `full` as the autonomy module's `[autonomy]` mail". The `[dobby intake]` line's `waitingClause` gives the count and first five numbers.
   - The kind stencil goes with the autonomy module's mail, so an orch reading the relayed dobby line gets no count-only step.

2. **LOW: F6 and F1 set**, `contracts/orchrole/role-intake.md`, the "intake report reaches you" paragraph (not changed by the fix).
   - It says the module's timer reports "when a listing finds only issues that wait for the operator's vetting".
   - A flood is also mailed when the listing holds trusted issues, so this is the same omission of the flood mail that F6 fixed in `docs/overview.md`.

3. **LOW: F1's twin in `docs/overview.md`** (about line 573, unchanged): "A listing with more waiting issues than one intake takes is a flood".
   - `internal/boardcli/doc.go`, the `intake start` help and the `intakeStart` doc comment now say every untrusted open issue counts, left-out ones included.
   - In the verb's output and in the autonomy module, "waiting" excludes the already-named issues. A reader can therefore take the overview sentence to state the old rule.

4. **LOW: F1's twin in `internal/autonomyengine/intake.go`**, the `intakeStart` struct comments (unchanged): "Waiting the untrusted ones not yet named".
   - In a flood, `Waiting` now holds the first of all untrusted open issues, already-named ones included (`untrustedOpen[:WaitingNamedFirst]` in `internal/boardcli/intakestart.go`).
   - The `Flood` field comment, "Waiting then holds only the first of them", reads "them" as the not-yet-named set.

Tool calls:
1. Repo-wide grep for flood and counting wording: my context showed only the files the fixer had opened or grepped.
2. Repo-wide grep for report "waiting" line and "whole list" wording: needed to check the F2 and F3 sets beyond those files.
3. Read `contracts/orchrole/role-intake.md`: my context held only grep hits from it.

No throwaway repository was created.
