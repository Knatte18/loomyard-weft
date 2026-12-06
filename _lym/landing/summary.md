# Farm setup script starts nothing at logon and removes old logon tasks

The farm machine's setup script, the one `lym gate farm pair` writes, no longer registers the logon task `lymfarm SSH`.
Nothing the script writes starts the farm at boot or logon.
The farm runs only while the script's keeper window is open, and a reboot leaves it down until the operator runs the script again.
The farm used to come up at every logon without the operator asking for it, and the operator does not want it up all the time.

Each run of the script now unregisters every scheduled task an earlier setup registered:
the task titled `lymfarm SSH` and any task whose action runs a `lymfarm-setup.cmd`.
It names each task it removes, and says so when it found none.
This replaces step 9, which registered the logon task.

## What changes

- `internal/gatecli/farmssh.go`: step 9 of `farmSetupScript` is the removal above, matching tasks by title or by an action that runs the script's file name.
  The `auto` argument is gone, so the script always ends with the closing pause, and the header and step 6 comments say a reboot stops SSH access.
  The final line says the farm is reachable while the `lymfarm SSH` window is open.
  A new `{script}` placeholder carries `lymdirs.FarmSetupScriptName` into the script.
- `internal/gatecli/pair.go`: the `pair` help text and the printed instruction no longer say "once" or "at every logon".
  They name a reboot and a closed keeper window as times to run the script again.
- `docs/gate-farm.md`: says the farm runs only while the keeper window is open, and that a reboot leaves it down until the script runs again.
- `internal/gatecli/farmdoc.go` and `internal/lymdirs/dirs.go`: doc comments follow.
- `internal/gatecli/farm_test.go`: `TestRenderFarmSetupScript` pins the removal and refuses any registration or logon or startup trigger in the script.
- `internal/gatecli/pair_integration_linux_test.go`: the printed-instruction check follows the new wording.
  The root-destination refusal in `TestFarmPair` now runs under the isolated ssh config.

## Design decisions

- There is one script, and it registers no task.
  Removal of the earlier tasks lives in that same script, so an operator who never runs a second tool still ends up with none.
- A task is matched by its title or by its action's command line, not by a fixed list of names,
  so a hand-made task that runs `lymfarm-setup.cmd` is removed too.
  A task of another name that runs nothing of the script is left alone.
- A failed removal sets the script's failed flag, so the script ends with `Setup failed` rather than `Ready`.

## To check by hand

- The setup script was not run on a Windows machine.
  On a machine that holds an earlier `lymfarm SSH` task, run the new script and check that the task is gone and the output names it.
  Run it again and check that it reports no task to remove.
- Reboot the farm machine and check that the farm stays down until the script runs.

## Merge danger

**Door:** one-way
**Blast radius:** gatecli
