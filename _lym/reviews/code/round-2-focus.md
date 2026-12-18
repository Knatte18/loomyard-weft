---
round: 2
focus:
  - "internal/beamcli/rootdrive.go, rootDrive: the verb takes the target beam down through orchcli.BeamDown, and removing the orch strand ends that pane and every process below it (internal/orchcli/stop.go). What happens when the verb is run from inside the target beam's own orch pane: do the dobby end, the owner write and the report still happen? If the diff refuses this case, does the refusal come before anything stops, fire only for the target's own orch pane, name a way forward, and appear in the rootDriveCmd Long text and the root-drive section of internal/beamcli/doc.go?"
  - "internal/beamcli/rootdrive.go, judgeRootDrive and rootDrive: the owner write needs a machine identity. With a config directory that does not resolve, is the verb refused before the beam is taken down, and does every refusal reachable after the stop name a way back?"
  - "internal/orchcli/stop.go: commit d80e61df makes the orch bring-down read a worktree with no reed session as having no orch strand. Do the lym orch stop help text and _lym/landing/summary.md describe this for every verb that shares the bring-down (lym beam stop, lym orch stop, lym beam root-drive)?"
  - "internal/beamcli/rootdrive_integration_test.go, TestRootDrive_HandsTheBeamsReleasedTaskToTheDobbyAbove: the board entry asks to show the dobby above starting the released task. Does the test show that, and if it only asserts the inputs of the start rule, do its name and doc comment claim no more than it checks?"
---

The entries cover the places where the diff's behaviour around the stop, the owner write and the shared bring-down is in question.
