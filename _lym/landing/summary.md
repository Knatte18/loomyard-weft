# Let an action hold named tasks' landings until it is done

A task that needs the effect of an action's script, such as a freshly deployed lym, could land before the script had run.
An action can now name such tasks in a new `holds` field, and none of them lands until the action is done or removed,
or the task is taken off the list.
A script's actions may add to `holds` only when its `action.scripts` entry has the new `holds_landings` key on;
it is off by default.
`docs/overview.md` now describes actions and holds as a whole, with lym's own deploy as the worked example,
and says when to use `landing.deploy` instead.

**On the board**

- A new hold must name an open task that is not a front task.
  Renames, removals and prunes treat `holds` as they treat `depends_on`; the move a raddle filing makes does not.
- A write that closes a cycle through a hold is refused,
  such as one that makes a front task wait on an action through a held task.
  The cycle check counts a held task as waiting for its action; no task's start waits on that edge.
- A running or done action takes no change of `holds`.
- On a draft, released or failed action that the operator released,
  a change of `holds` by any other session turns it back into a draft.
- The `Actions` table of the README and the hub view marks held tasks `(held)`,
  and the report of a failed action names them among what waits on it.

**At landing**

- A held run waits in `Finalize` with no parent lock held, and no batch takes it.
  A queue entry it already has stays, unless the hold is found under the lock, which removes it.
- It shows the action's handle on its board status.
  `lym loom pause --after Finalize` ends the wait.
- The holds are read again under the parent lock right before the parent moves or the pull request is merged.
- A held run takes no run place, so the tasks the action waits on can start,
  and the dobby treats its wait as declared rather than stalled.
- `internal/landingshed` still reads no board: the holds reach it through `HoldDeps`, which `internal/loomcli` wires.

**Limits**

- A board that cannot be read, or that holds no entry, holds every landing until it reads, also where no action exists.
- A hold written after the last read under the lock does not stop that landing,
  and no hold stops a pull request the operator merges on GitHub.
- A hold made on another machine counts once this machine has pulled the board.
- An older lym does not see holds.
  Before the first action with `holds`, update lym on every machine of the hub,
  and let every run driver started before the update end, or restart it.

**To check by hand**

- Confirm that changing an action's script to one without `holds_landings` should be refused
  while the action lists any held task,
  although a slug already listed is otherwise not judged again (`checkAddedHolds` in `internal/boardengine/actionhold.go`).
- Confirm that an absent board file holds the landing rather than reading as "nothing holds"
  (`landingHoldDeps` in `internal/loomcli/landinghold.go`).
- No end-to-end test holds a queued run only after the batch leader has taken it,
  so read the leader's second check before the move (`stands` in `internal/landingshed/finalize_batch.go`).
- Compare the wording for a held landing in `contracts/specs/loom-status-spec.md`
  with `parentLockWaiting` in `internal/loomcli/reviewstatus.go`.
- Two tests this change edits in `cmd/lym` were not run:
  `TestDaemonWakeups_UnboundedWaitsStayAboveTheFloor` and `TestFileLength_ProductionFilesKeepToTheCapAndTheRatchet`.
  Run them with
  `go test ./cmd/lym -run '^(TestDaemonWakeups_UnboundedWaitsStayAboveTheFloor|TestFileLength_ProductionFilesKeepToTheCapAndTheRatchet)$'`.

## Merge danger

**Door:** one-way
**Blast radius:** landing

The board gains the `holds` field, the script config the `holds_landings` key
and a landing queue entry the `until_rejoin` mark, all of which other lym binaries read.
A revert leaves what was written with them: an older lym ignores the holds and refuses the unknown config key,
and it reads a failed outcome marked `until_rejoin` as a standing failure.
