# On Septim: keep the farm up overnight with no one watching

`septim-unattended-setup` · Note · user, farm

On Septim:

1. Settings → Windows Update → Pause updates, for as long as Septim stands on overnight, so no update restarts it at night:
   a Windows farm that reboots to the sign-in screen serves nothing until you sign in.
2. In `%UserProfile%\.wslconfig`, under `[wsl2]`, set `memory=48GB`; WSL takes half the 64 GB by default, and swap is 0.
   Then run `wsl --shutdown`, and after it `schtasks /run /tn "lym farm logon"` once step 3 has registered that task.
3. Once Septim's WSL runs the release with `lym peer start` (`lym version` there names c24da7b61 or later),
   run `lym peer start` inside the distribution as your own user.
   It prints each root step still missing; run `lym-farm-setup.cmd` from Windows at the `\\wsl.localhost\…` path it prints,
   and the peer setup script inside the distribution with the command it prints.
   The Windows script asks for administrator rights and registers the logon task `lym farm logon`,
   which opens the minimized `lymfarm SSH` window and points the SSH and discovery ports at WSL's address.
4. Sign out and in again, or reboot and sign in, and check that the task set the port proxy with no prompt:
   from Neve, `ssh` to the farm port answers.
   If it does not, read `%ProgramData%\lymfarm\logon.log`, and run `lym-farm-setup.cmd` again as administrator.
   This is the hand check the landing of `peer-start-root-steps` (c24da7b61) asks for.
5. After the next landing on Neve, check that its automatic deploy reached Septim end to end:
   `lym version` inside Septim's WSL as the farm user names the new release.
   This is the hand check the landing of `farm-release-swap-back` (0cd1c1383) asks for, the first deploy over a login that runs no lym.

With Septim down, every gate call falls back to Neve, slower but still running.
