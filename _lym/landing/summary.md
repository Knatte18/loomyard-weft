# Farm setup script starts nothing at logon, removes earlier logon tasks

The farm machine's setup script, which `lym gate farm pair` writes, registered itself as an elevated scheduled task `lymfarm SSH` with an at-logon trigger.
The farm therefore came up at every logon without the operator running anything.
The farm should start only when the operator runs the script by hand.

## What changes

- The script registers no scheduled task.
  Its step 9 now unregisters every scheduled task an earlier setup registered:
  the task `lymfarm SSH`, and any task whose action runs a `lymfarm-setup.cmd`, found by matching the action's program and arguments against the escaped file name.
  It prints the path and name of each task it removed, or says there was none.
- The script's header, the comment of step 6 and its closing `Ready` line say the farm runs only while the keeper window is open,
  and that a reboot leaves it down until the script runs again.
  The `auto` argument, which only the logon task passed, is gone, so the script always ends with `pause`.
- `lym gate farm pair`'s help and printed instructions, and `docs/gate-farm.md`, say the same.

## Design decisions

- The match on the script's file name takes it from `lymdirs.FarmSetupScriptName` through a new `{script}` placeholder, so a rename of the file reaches the cleanup.
- A task whose action runs some other script, such as one a setup by hand made, is left alone: only the two kinds of task above are lym's to remove.

## Tests

`TestRenderFarmSetupScript` now asserts that the rendered script holds the unregister step and its two matches,
and that it holds no `Register-ScheduledTask`, `New-ScheduledTaskTrigger`, `-AtLogOn` or `-AtStartup`.
On the code before this change the test fails on the logon trigger and the missing unregister step.

## Merge danger

**Door:** two-way
**Blast radius:** farm
