# Share passed test tiers across a hub's worktrees by tree hash

`lym gate test` carried a passed tier forward only within one worktree's `green.json`.
A pass in one worktree never spared the same run in another, though both tested the same tree.
A beam's landing, for one, runs the parent's finalize gate on a merged tree that its last member's landing gate had just passed in another worktree.
On a hub whose gates take half an hour, each such repeat costs that half hour.

Now a call inside a hub also reads a hub green record, `green-hub.json` in the hub's gate directory, for HEAD's tree.
Every pass the call records goes to both the worktree's record and the hub's.
A tier carries when either record holds a pass of the same tree, tier fingerprint and args.
Any change of the tree, such as a parent commit the beam lacks, or of the tier declaration or args, still runs the tier.

Closes #401

## Where a gate can meet an already-gated tree

The reuse sits in `lym gate test` (`runTest` calls `openGreen`), so it covers each site that runs a gate through that command from inside a hub.
A call from a plain worktree outside a hub reads no record.
The sites, and whether their tree can equal one gated before:

- The writer's own run: the tree can equal one gated before only when the run repeats on unchanged code, which the worktree's own record already served.
  It gains from the hub record only when another worktree passed the same tree.
- Code-Review's fixer: the same; a fix changes the tree, so a pass is reused only when the fixed tree matches one already passed.
- Parent-Align: the tree after the parent's commits differs from every tree gated before unless the parent added nothing to it, so it normally reruns.
- Finalize: its gate key carries only a pass of the exact tree.
- A beam's landing: the merged tree can be the one its last member's landing gate passed in its own worktree, which is the case behind #401.
- A landing batch's chain gate: its tree can be one a member's pre-verify passed.

Each site reuses a pass only when its tree, tier fingerprint and args match one recorded.
The diff changes only `gatecli` and its hub record; it adds no per-site code, so this list is the reading of those sites, not a change to each.

## Design decisions

- The hub record is a separate file with the worktree record's entry format and join rules, so the existing record code serves both.
  `green-hub.json` is not `green.json`, since the prime worktree's gate directory is the hub's.
- The hub record holds only passes that ran on their tree, never an inert carry, so it never vouches for a tier nobody ran.
- It keeps the entries of the 50 trees written last (`hubGreenTreesKept`), so it stays bounded across worktrees.
- A call outside a hub reads and writes no hub record.
- A failure to write either record is logged and decides nothing: every tier runs.
- A call reads the hub record's entries for HEAD's tree only, and the log of one pass named by both records is listed once in a carried tier's report.
- `hubgeom.GateDir` is new and names the hub's gate directory, which `GateSlots` now uses too.

The bound on a carried tier widens: it trusts a pass over the same tree, tier declaration and args on any worktree of the hub, so a flaky test that passed once is not rerun anywhere in the hub.
The record never leaves the machine.
`doc.go` and `PATTERN-gate-slot.md` state this.

## To check by hand

No hand run was made.
Tests added: `TestGreenRecord` covers a hub write keeping the 50 trees written last, and `TestGreenRunRecordPass` has a row for a pass carrying across worktrees.
A reviewer may land a beam whose last member's landing gate passed and confirm the beam's finalize gate reports the carried tier and the run it reuses.

## Merge danger

**Door:** two-way
**Blast radius:** gatecli

The change lives in `gatecli` and `hubgeom` (`GateSlots` now calls the new `GateDir`).
At run time it reaches every worktree of a hub, since one worktree's pass now spares another's run.
A wrong tree match would skip a tier that should have run.
