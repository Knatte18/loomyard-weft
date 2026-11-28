# Read the Septim gate farm study and decide each mode

`septim-farm-followup` · Note · research, gate

The Septim study has landed (`14bd8324e`): `docs/research/gate/septim-farm-study.md` answers how much work, and how real, a WSL2 gate farm on Septim is in its stored and ephemeral modes.

The operator reads it with the orch and decides, for each mode, whether to build it.
A mode chosen to build goes into note `remote-gate-farm`, which then runs as a motif; a mode not chosen is dropped from that note.
