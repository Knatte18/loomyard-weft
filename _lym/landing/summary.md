# dobby: resume runs when a pause lifts, and add tender pause holds

A run that stopped under a `lym tender pause` stayed stopped after the pause lifted,
until someone resumed it by hand.
The dobby now resumes it.
For a run that has to stay stopped, `lym tender pause <slug> --hold <reason>` sets a hold.

## What changes

**Resume on lift.**
Once no pause covers a run, the dobby gives it a full pass if it still stands at the stop it made under the pause.
The pass goes at the lift, at a dobby start and on each probe tick until the run moves on.
Its child start passes `--no-wait`, so the dobby's tick is not blocked:
a resume of a child whose driver has not parked is refused at once and tried again on a later tick.
These runs are left alone:

- another pause still covers it;
- it has moved on from that stop;
- a hold covered it at any point since the pause began;
- a pause intent still holds it paused, as one from `lym batten pause` does;
- its work already reached its parent (that case keeps its existing finishing path),
  a cancel is under way, its driver lock is held, or its verdict neither acts nor waits on a shed pause.

**Holds.**

- `--hold <reason>` needs a slug.
  If the slug already has a live entry, such as an operator's pause or a `bolt-hold` entry, the reason is set on it.
- `lym tender resume` with no slug leaves holds standing; only `lym tender resume <slug>` lifts one.
  The run then waits for a manual resume.
- A `bolt-hold` entry carrying a hold reason is not lifted when the adopt's hold clears:
  it becomes a hold entry with caller `dobby`, its sessions still held.
  When the adopt's hold moves to another machine, the entry is rewritten in place.
- Refusals and held lines for a hold name its reason and the slug's resume.

The resume on lift is described in the orch role text and the `dobbyengine` package doc,
and holds in the orch role text and the `tender` help and package docs.
`docs/overview.md` adds `--hold` to the `lym tender pause` synopsis.

## Design decisions

- The pause record's entry gains `hold_reason`.
  The dobby's run state gains a `pause` episode, persisted so that a restarted dobby answers a lift it did not see.
- The stop a run makes while covered is identified by its state, row and history position, not by its cause.
- A stop the dobby did not watch happen counts if the newest history entry is no older than the pause.
  The comparison is to the second, the precision of history times,
  so a stop made in the pause's own second but just before it also counts.
- A hold set and lifted between two ticks is still seen, through the resume time on the retained entry.

## To check by hand

- Any stop made while a pause covered the run counts as that pause's hand-back,
  including an awaiting hand-off, or a block or failure the pause did not cause, and the lift resumes it
  (`nextPauseEpisode` in `internal/dobbyengine/pauselift.go`).
  The intended rule is to resume only from the hand-back for the lifted pause; decide whether this reading is acceptable.
- A stop that leaves no history entry, such as a launch that never became ready or an agent that died,
  made before the dobby's first tick under the pause, is never resumed,
  because the newest entry's time predates the pause (`nextPauseEpisode`, same file).
- No end-to-end run of pause, hand-back and lift against a live hub is part of this change;
  the dobby side is tested over fake runs.

## Merge danger

**Door:** two-way
**Blast radius:** hub
