# On Septim: let WSL use 48 GB

`septim-wsl-memory-48gb` · Note · user

On Septim: raise the memory WSL may use, so the farm RAM root and the test processes of its slots both fit.

- In `%UserProfile%\.wslconfig` on the Windows side, under `[wsl2]`, set `memory=48GB` (Septim has 64 GB).
- Run `wsl --shutdown`, then start WSL again; the farm comes back with it.
  Runs on the farm at that moment fail their gate call and rerun it.

Or open the Septim link with `septim-open`, and the orch makes the change.
