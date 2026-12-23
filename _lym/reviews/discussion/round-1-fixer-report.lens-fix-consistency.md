```yaml
lens: fix-consistency
outcome: reported
```

Task: check that the fix's changes agree with their surroundings (lens fix-consistency).

1. **MEDIUM, D10 check 3 against the new rename rule.**
   - Summary: check 3 still rejects what the new text lets a rename block write.
   - Evidence: check 3 says the worker wrote "in the code campaign only files of the block's package". The new bullet says "For a rename block, every changed file of the campaign's scope belongs to the block", and D14 lets it write any file of the scope that uses the name.
   - A rename block that edits a second package through Edit, now the normal path on loomyard since D14 chose edits, fails check 3 as written.
   - The same holds for a repair block that names files of several packages (D13). The new bullets speak of "the block's package" in the singular and never mention repair blocks.

2. **MEDIUM, D17's `--leave-out` against D15's settled rule.**
   - Summary: `--leave-out` now acts mid-run and makes a commit, but D15 does not know that commit.
   - Evidence: D15 counts a block as settled by its trailer commit "whatever the state file says, unless a later `redo` or `refresh` commit names the block as reopened". After a crash between the leave-out commit and the state write, the area's blocks read as settled while their files stand at base.
   - Neither D15's exception nor D17 says that the leave-out commit names its blocks.

3. **LOW, D14's clearing rule against `--leave-out`.**
   - Summary: only a step that "reopens a block" clears a wave's green, and leaving out a settled area in an already gated wave reopens none.
   - Evidence: D14 "A step that reopens a block, `redo` and `refresh` included, clears the green of the block's wave". D17's Bound says "the gate runs again after it", but nothing makes `next` wait for that gate, so only `finish` enforces it.

4. **LOW, D14 "its gate runs once, before `finish`".**
   - Summary: this is stale for the text campaign.
   - Evidence: D17 now requires a green gate recorded at `HEAD`, and its Bound says the gate runs again after `--leave-out`.

5. **LOW, the background-call constraint's last bullet.**
   - Summary: it points to a D15 step that does not cover its case.
   - Evidence: the bullet says of a lead whose call ended early that "D15's first step after a resume picks it up". A call stopped at memory pressure ends with no resume of the coordinator, and D15 states the `status` then `lead` step only "After any resume".

6. **LOW, `## Auto-mode assumptions` and the support log's question ledger.**
   - Summary: D7's new default of 40 anchors per split block is missing from both.
   - Evidence: the assumptions list the writer's first values ("Three pilot blocks per kind, the sampling shares, the error limit and the area size"), and the ledger lists the same kind of auto-pick. Neither names the new number.

No further tool calls made, and no throwaway repository created.
