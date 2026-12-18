# On Septim: keep the farm up overnight with no one watching

`septim-unattended-setup` · Note · user, farm

On Septim:

1. Settings → Windows Update → Pause updates, for as long as Septim stands on overnight, so no update restarts it at night.
2. In `%UserProfile%\.wslconfig`, under `[wsl2]`, set `memory=48GB`; WSL takes half the 64 GB by default, and swap is 0.
   Then run `wsl --shutdown`.
3. Run the farm setup script there once more, with any open `lymfarm SSH` window still open.
   It registers the scheduled task `lymfarm SSH`, which starts WSL at boot with no one logged on and points the port proxy at WSL's address,
   so no task is made by hand.
   Check that the window closes, the task is registered and running, and the port answers.
   This helps only when the password asked at boot is the Windows sign-in; a BitLocker PIN before Windows starts holds every start.
4. Run the script a second time: one `wsl.exe -u root -e sleep infinity` runs, and no second keeper `powershell.exe` is left.
5. Reboot, log on to nothing, and run `ssh` to the farm port from Neve.
   If the farm does not answer, read `%ProgramData%\lymfarm\keeper.log`; a missing log may mean the task cannot write there or did not start.
   If `wsl.exe` does not start under the task's S4U logon, set the task to run with the account's stored password in Task Scheduler.
6. After the next landing on Neve, check that its automatic deploy reached Septim end to end:
   `lym version` inside Septim's WSL as the farm user names the new release.
   This is the hand check the landing of `farm-release-swap-back` (0cd1c1383) asks for, the first deploy over a login that runs no lym.

The setup script's boot start was never run on Windows before this; steps 3 to 5 are its first check.
With Septim down, every gate call falls back to Neve, slower but still running.
