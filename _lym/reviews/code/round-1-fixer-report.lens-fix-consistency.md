```yaml
lens: fix-consistency
outcome: reported
```

Task: fix-consistency lens over the F1–F3 change set. Two LOW findings.

1. **LOW**, `internal/gatecli/green.go`, `greenEntry` doc comments: the type and `Tree`/`Commit` comments still say every entry is a pass on its own tree.
   - They read "greenEntry is one tier pass", "the tree and commit it passed on" and "Tree and Commit are HEAD's tree and commit when the tier passed".
   - The new field beside them says `CarriedFrom` "is empty for a pass run on this tree", so an entry with it set had no pass on `Tree`.
   - F1's `fix` asked for the `greenEntry` doc to say this, and only the field comment was added.

2. **LOW**, `docs/dotnet-hub.md:142`, a sibling of the line added at 117: "Finalize carries that run from the green record when no commit landed between" no longer always holds.
   - Parent-Align's gate can itself be carried over inert-only history. Its entry then has `carried_from` set, and Finalize skips it and runs the tier, although no commit landed between.
   - The new row in `TestGateTest_Scopes` shows that order: `parent-align` is carried, then `finalize` runs `./...`.

A smaller wording point, not counted as a finding: in `computeScope`'s doc comment (`scope.go`), the inserted Finalize sentence now separates "A tier with neither runs whole" from the two bases that "neither" refers to.

I found no disagreement in `doc.go`, the `FinalizeGateKey` comment, the change description or the other doc comments the fix touched.

Tool calls:
- A repo-wide grep for carry and green-record wording, to find sibling descriptions my context lacked; its output was too large to use.
- A narrower grep plus `git diff main...HEAD -- internal/gateslot/tiers.go`, because my context did not show the other sites or the branch's `tiers.go` change.
