# Add `lym beam root-drive` to make a self-driven beam root-driven

`lym adopt <slug>` makes a root-driven beam self-driven, with its own dobby and orch, and until now nothing reversed it.
`lym beam root-drive <slug>` is that reverse.

## What it does

- It runs from the prime or any beam, on the machine that owns the beam, and refuses before anything stops, each refusal naming its way forward:
  `root` or a task pair or a slug with no beam pair here (the existing target resolution of `start` and `stop`),
  an entry that is not an open beam project, a beam that is root-driven already, a beam another machine owns,
  and a beam whose worktree above another machine owns.
- It takes the beam's orch and dobby down through `orchcli.BeamDown`, as `lym beam stop <slug>` does.
- Only then does it make one pulled and pushed owner write that clears the beam's recorded owner and sets its root-driven mark.
  The new `OwnerRequest.RootDrive` mode in `boardengine` does this; it goes with slugs alone and leaves an entry that is no beam, or is root-driven already, untouched.
  An entry another machine owns is reported lost, as for any owner write without takeover.
- From the mark on, the dobby and orch of the nearest self-driven worktree above drive the beam's tasks, runs and landing.
  They already read the mark at every tick (`DriverOf`, `DobbyTasks`, `DobbyRuns`, the driven-beam landing and describe steps), so runs in flight are picked up where they stand and nothing restarts.
- The envelope reports what the stop took down, whether the write stood, the worktree that now drives the beam, and the way back: `lym adopt <slug>`, then `lym beam start <slug>`.

## Design decisions

- **Stop before the write.** Writing the mark first would let the beam's own dobby, whose owner check still reads this machine, drive the beam's runs beside the dobby above. Stopping first means a failed stop leaves the beam self-driven, and the refusal names `lym beam start <slug>` to bring it back.
- **A third refusal: the worktree above owned by another machine.** A root-driven beam reads the owner of the worktree above it. When another machine owns that worktree, the write would hand the beam's pair and runs on this machine to that machine, which breaks the requirement that nothing is lost. The refusal names `lym adopt` of the subject above.
- **Verb name and module.** The verb sits in the beam module beside `start` and `stop`, since it takes the beam down and changes how the beam is driven; `lym adopt` stays the way in the other direction.
- The board write reuses the owner write's pull, commit, push and settle machinery instead of a new writer, so the owner write stays the only writer of a beam's owner.

## Docs

The beam package doc gains the verb and a `# root-drive` section.
The glossary, the README and the overview name the verb beside `lym adopt` where they said only `lym adopt` changes how a beam is driven.

## Tests

- `TestRootDrive_HandsTheBeamsReleasedTaskToTheDobbyAbove` (tier 1, `internal/beamcli`) builds a hub with the self-driven beam `b`, owned here, and its released member `t1`.
  Before the verb, the prime's dobby reads `t1` under `b`, whose own dobby starts it.
  After `lym beam root-drive b`, the board holds `b` root-driven with no owner, and the prime's dobby reads `t1` under the prime, owned here, so its start step starts it.
  A second call is refused as root-driven already.
- `TestOwnerWritePlan` gains rows for the root-drive write: a self-driven beam cleared and marked while a named non-beam is left alone, a beam another machine owns reported lost, and a write under a prime another machine owns standing but reading as lost.
  `TestOwnerAndHoldWrites_RefuseABadRequestBeforeTheBoard` gains a row refusing the root-drive mode beside takeover.

## Merge danger

**Door:** two-way
**Blast radius:** beam
