# On Septim: WSL autoMemoryReclaim at the 32 GB cap

`septim-wsl-memory-48gb` · Note · user

On Septim: let WSL hand memory it no longer uses back to Windows, keeping the 32 GB cap so a game beside the farm has room.

- In `%UserProfile%\.wslconfig` on the Windows side, keep `memory=32GB` under `[wsl2]`.
- Add an `[experimental]` section holding `autoMemoryReclaim=gradual`.
- Run `wsl --shutdown`, then start WSL again; the farm comes back with it.
  Runs on the farm at that moment fail their gate call and rerun it.

Or open the Septim link with `septim-open`, and the orch makes the change.
