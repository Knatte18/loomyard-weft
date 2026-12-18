# beam: add `root-drive` to make a self-driven beam root-driven again

`lym adopt <slug>` makes a root-driven beam self-driven, and nothing did the reverse.
The new `lym beam root-drive <slug>` does.

It takes the beam's orch and dobby down as `lym beam stop <slug>` does.
It then clears the beam's owner and sets its root-driven mark in one pushed board commit.
The dobby and orch of the nearest self-driven worktree above drive the beam's tasks and ask its landing from their next tick.
Runs in flight are left running for that dobby to pick up.

## Design decisions

- **Stop first, write second.** The beam's own dobby and the one above never drive the same runs at once.
  A stop that fails leaves the beam self-driven.
- **An error from the board write can leave the beam root-driven**, with its orch and dobby already down.
  A push that fails or stays deferred can keep the commit on this machine, unpushed, and `lym board sync` carries it.
  The error's way forward says to run the verb again, which then refuses the beam as root-driven already.
  A write that stands while another machine owns the worktree above returns an error too.
- **Refusals come before anything stops**, each naming a way forward:
  - the prime, or a slug with no beam pair on this machine;
  - an entry the board does not hold as an open beam;
  - a beam that is root-driven already, or that another machine owns;
  - a beam whose worktree above another machine owns, since a root-driven beam moves with that worktree;
  - a machine whose identity cannot be established;
  - a call from the beam's own orch pane, which the stop would end before the board write.
- **Board write.** `boardengine.OwnerRequest` gains `RootDrive`, which goes with `Slugs` alone.
  It changes only open beams that are self-driven.
- **No reed session.** The orch bring-down now treats a worktree with no reed session as having no orch strand.
  `lym beam stop` and `lym orch stop` report the orch as not removed there instead of failing.
  The pawl run's beam bring-down and the beam stop of a batten cancel now also go on past such a worktree.

## To check by hand

- Run `lym beam root-drive` on a beam with a live orch and dobby and a run in flight.
  Confirm both go down, the run keeps going and the dobby above picks it up.
  This was not run.
- Run it from inside that beam's own orch pane (`internal/beamcli/rootdrive.go`, `rootDrive`) and confirm it refuses with the orch still up.
  Without the refusal the stop would end the command before the board write.
  Tests cover the pane detection in `internal/orchcli`, but none drives the refusal through the verb.
- The integration test shows that the released task moves under the prime, owned by this machine.
  It does not run a dobby start, so confirm that the dobby above starts such a task.

## Merge danger

**Door:** two-way
**Blast radius:** beam
