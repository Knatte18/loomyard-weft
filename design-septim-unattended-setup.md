# On Septim: keep the farm up overnight with no one watching

`septim-unattended-setup` · Note · user, farm

On Septim:

1. Settings → Windows Update → Pause updates, for as long as Septim stands on overnight, so no update restarts it at night.
2. Run the farm setup script there once more.
   It registers the scheduled task `lymfarm SSH`, which starts WSL at boot with no one logged on and points the port proxy at WSL's address,
   so no task is made by hand.
   This helps only when the password asked at boot is the Windows sign-in; a BitLocker PIN before Windows starts holds every start.
3. In `%UserProfile%\.wslconfig`, under `[wsl2]`, set `memory=48GB`; WSL takes half the 64 GB by default, and swap is 0.

With Septim down, every gate call falls back to Neve, slower but still running.
