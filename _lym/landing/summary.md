# Refuse a jacquard start with no stored record; name its seed row

The jacquard recipe has no Discussion: its Record-Seed row seeds the run's decision record from the record stored on the entry.
An entry that holds no stored record therefore has nothing to build from.
Before this change such a run started, made its worktree and status file, and only then went Stuck at Record-Seed.
The decision verbs also read a jacquard run as one whose Discussion writes the record, so their Record-Write checks never applied to it.

## What changes

- `loomrecipe.NeedsStoredRecord(recipe)` reports whether a recipe's expanded rows hold a seed row and no record row.
  It is true for jacquard and false for tapestry, darn, motif and raddle.
  `loomrecipe.NoStoredRecordRefusal(slug)` words the refusal's shared opening, filled from `shedrun.RecipeJacquard`:
  `<slug> runs the jacquard recipe, which builds from a stored decision record, and it holds none`.
- `lym batten run` and `step`: the start guard (`internal/battencli/startguard.go`) gains a `StoredRecord` check beside raddle's.
  For a run or step with no status file, an entry whose recipe needs a stored record and holds none is refused before any worktree is made.
  Its way forward is `lym board upsert '{"slug":"<slug>","recipe":"tapestry"}'`, then `lym batten run <slug>`.
  A slug whose run is done meets `doneSlugRefusal` first, as before.
  A recipe no task worktree runs is left to the existing child-recipe refusal.
  `raddleRefusal` becomes `startRefusal`, since both checks return it, and both read the stored record through `entryRecordStored`.
- `lym loom start`: `seedAndCommitBootstrap` stats the status file before `loomshed.Seed`.
  On a first start of a recipe that needs a stored record, it reads the entry and refuses one that holds none, so no status file is written.
  The run's recipe comes from its seed, which an edit of the entry does not change, so the way forward names two cases.
  A pair batten made is cancelled with `lym batten cancel <slug> --remove`, its entry's recipe set to tapestry and released, and run again.
  Any other pair removes its seed and re-seeds it as tapestry with the seed's driver and parent kept, as `disagreeingSeedRefusal` does, then starts again.
  A resume, and a start over an existing status file, pass over the check; Record-Seed's own Stuck guards an entry that lost its record later.
- The decision verbs (`internal/loomcli/decision.go`) treat a Record-Seed row as they treat Record-Write.
  The `rowWritten` seam becomes `recordRow`, which returns the recipe's row that writes the record from the entry:
  the Record-Write row, or the Record-Seed row of a recipe with no record row, read through `loomrecipe.EngineRow`.
  `recordWritePending` counts that row among the rows before the record is written.
  The refusals behind `decisionWayRecordStart`, `decisionWayRecordResume`, `decisionWayRecordGoto` and `decisionWayUncommittedGoto` name that row,
  so a jacquard run is sent to `lym loom goto --to Record-Seed` and a darn run to Record-Write as before.
  Tapestry's decision verbs still read Discussion as the record's writer.

## Design decisions

- The stored-record check sits in the bootstrap helper that `lym loom start` and `lym loom step` share.
  A first `step` of such a run is refused the same way, at the seed stage, so it reports the kind `unseeded`.
- Batten gains no clear of a done motif run for jacquard.
  A finished motif run turns its entry into a Sketch, which only a raddle run takes,
  so jacquard builds the parts raddle files and other discussed tasks.
- The Record-Seed recovery tests over real pairs follow the way forward up to the row the resume runs.
  A tapestry run Stuck at Record-Seed moves onto Discussion-Write with `goto`.
  A jacquard run re-seeded as tapestry moves the same way, and its next start commits the tapestry seed while the run stays at Discussion-Write.
  Driving Discussion itself on resume needs a tmux server, which those tests do not start.

## Tests

- `TestNeedsStoredRecord` and `TestEntryRecordRow` pin the predicate and the record row per recipe.
- `TestDecisionVerb_Refusals` gains Record-Seed rows for a missing and an uncommitted record before and past the row.
- `TestStartGuard_Refuse` covers the new seam's refusal, its skip on a resume and its probe error.
  `TestReadStoredRecordStartRefusal` drives the probe over fixture boards.
- `TestNoStoredRecordStartRefusal` pins the loom start refusal's full text.
- Over real hubs: `TestArmAt_JacquardEntryWithNoStoredRecordRefusesBeforeAnyWrite` pins batten's refusal with no seed, status file or worktree.
  `TestLoomStart_JudgesAStoredRecordOnAFirstStartOnly` pins the loom start refusal,
  and that an entry with a stored record, an undiscussed tapestry entry and a start over an existing status file pass it.
  `TestRecordSeedStuck_RecoveriesMoveTheRunOntoDiscussion` follows both recoveries.
  `TestDecisionAdd_JacquardRunTakesTheRecordSeedPath` drives `decision add` on a jacquard run before and past Record-Seed.

## Merge danger

**Door:** two-way
**Blast radius:** loom
