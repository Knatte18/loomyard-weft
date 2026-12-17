# Check on a Windows farm machine that the farm comes back after a reboot with no one logged on

`farm-boot-restar-followup-f717e5` · Note · enhancement, farm, deploy

The farm setup script registers the scheduled task `lymfarm SSH` with a startup trigger and an S4U principal. It was never run on Windows, and no run agent can do that, so the review accepted the claim unverified.

To check on a farm machine such as Septim:

1. Run the new setup script on a machine with an open `lymfarm SSH` window: the window closes, the task is registered and running, and the port answers.
2. Run it again: one `wsl.exe -u root -e sleep infinity` runs, and no second keeper `powershell.exe` is left.
3. Reboot, log on to nothing, and run `ssh` to the farm port from the hub's machine.
4. If the farm does not answer, read `%ProgramData%\lymfarm\keeper.log`. A missing log may mean the task cannot write there or did not start.

If `wsl.exe` does not start under S4U, the script's principal needs another logon type, such as a stored password.
The note `septim-unattended-setup` has the operator create a startup task by hand in its step 2, which this script's task is meant to replace.

The arbiter of run farm-boot-restart left this work outside the run when it ruled finding F3 of round 1 at Code-Bouncer: Accept the boot claim without a Windows run, and keep the sentences that say the farm comes back after a reboot, in the docs, the comments and the script's Ready line, since the board entry asks for them. The fixer makes one edit, in docs/gate-farm.md right after the sentence that names `%ProgramData%\lymfarm\keeper.log`: say that, should the farm not answer after a reboot, the operator reads that log, and that where it shows `wsl.exe` does not start with no one logged on, the task `lymfarm SSH` may need to run with the account's stored password, set in Task Scheduler, which a later run of the setup script sets back. This ruling replaces the finding's "The fixer makes neither change on its own". Keep the "To check by hand" section of the change description, which says the script was not run on Windows.
