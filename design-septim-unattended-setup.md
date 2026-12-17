# On Septim: keep the farm up overnight with no one watching

`septim-unattended-setup` · Note · user, farm

On Septim:

1. Settings → Windows Update → Pause updates, for as long as Septim stands on overnight, so no update restarts it at night.
2. Task Scheduler → Create Task, trigger At startup, with Run whether user is logged on or not,
   running `wsl.exe` so WSL and the farm server start after a restart, before anyone logs in.
   This helps only when the password asked at boot is the Windows sign-in; a BitLocker PIN before Windows starts holds every start.
3. In `%UserProfile%\.wslconfig`, under `[wsl2]`, set `memory=48GB`; WSL takes half the 64 GB by default, and swap is 0.

With Septim down, every gate call falls back to Neve, slower but still running.