# Judge a resume's adopt hold under the pause record lock

`Resume` in `internal/tenderengine` read the board's adopt hold before it took the pause record's lock.
It then used that snapshot inside the locked update to decide which bolt-hold entries to keep and which replacement entries to write.
Say a hub-wide `lym tender resume` read the hold as not standing, and an adopt's hold and its bolt-hold entries landed before the update ran.
The resume then lifted those fresh entries and wrote no replacements.
Their sessions got resume lines and their pair pushes spawned while the adopt hold stood.
The refusal of a slug resume whose own entry is a bolt-hold one had the same read-then-act shape.

## What changes

- The lift reads the hold inside the pause record update, through the new `readResumeHold`.
  It also refuses a slug whose own entry is a bolt-hold one while the hold stands.
- A slug resume still runs the same check before `Clear`, unlocked, so a refused slug normally has nothing cleared.
  The check under the lock decides.
- `Deps` gains a `PullBolt` seam that `Resume` calls before it takes the lock.
  `Deps.BoltHold` now reads only the local Bolt.
  In `internal/tendercli`, the former `boltHoldState` is split into `pullBolt` and a local-only `boltHoldState`.

## Design decisions

- The fix requested was a single line: read the hold inside the update.
  The read seam also pulled the Bolt, and a git pull can run as long as its network timeouts.
  Under the pause record's lock, it would hold up every pause, revive and creel delivery claim waiting on that lock.
  So the pull now runs before the lock and only the local read runs under it.
  The dobby also reads the hold from the local Bolt, so both sides judge the same state.
- If an adopt lands between the unlocked check and the lift, `Clear` has already run when the locked check refuses the slug.
  That window is the one the locked check closes for the lift itself, and the refusal leaves every entry live.

## Tests

`TestResume` gains two rows in `internal/tenderengine/resume_test.go`.
In each, the adopt lands from inside `Clear`, which runs after the old unlocked read and before the lift:

- A hub-wide resume keeps the bolt-hold entry the adopt wrote and pushes no pair.
- A slug resume is refused with the bolt-hold refusal, and the slug's bolt-hold entry stays live.

Both rows fail on the old code, where the stale snapshot lifts the entry.

## Merge danger

**Door:** two-way
**Blast radius:** tender
