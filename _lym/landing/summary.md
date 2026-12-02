# Report the first trial of the gate farm on Septim

Adds `docs/research/gate/septim-farm-trial-2026-12-02.md` and its entry in `docs/research/README.md`.
No code changes.

The report records what a first pairing and use of the farm on Septim showed, over SSH to WSL2 as root:

- The farm's start script, applied by hand, fetched `lymfarm` by digest across the LAN and the server connected with two slots; `sha256sum` is present in the base distribution.
- Septim was not set up as `docs/gate-farm.md` says (8 GB of swap on, `.wslconfig` out of reach), so swap was turned off in WSL2 for the start; with swap off the start probes passed.
- A real `apt-get update` and install as root, with the held-lock answers, agree with the recordings in `internal/farmserve/testdata/apt-get` in exit codes and lock-refusal wording; the differences are package state and pids.
- The caller's name resolves from inside WSL2, and the farm's server held one connection to the caller's listener.
- Across the runs, the root filesystem changed only under `/var/lib/lymfarm`; run files live on the RAM root, about 4 GB while one run was active.
- `/mnt/wslg` is mounted while `guiApplications=false` is unset, so the question of whether it goes away stays open.
- tmux-tier tests fail in bulk on the farm: a run of another tree took 1 241.7 s with 341 failed of 39 282, with `no server running` and `server exited unexpectedly` on sockets under the RAM root, and a `reedengine` test process sat idle for over 16 minutes; its cause is not isolated.

## Design decisions

- Pairing was applied over SSH instead of through a Windows console, as the report's access section says; the console paste, the desktop shortcut, the "Press a key" wait and the Windows listener lock probe were left out.
- The concurrent pair of runs, the peak memory beside a full RAM root and the verdict parity with Neve are not measured: two `--upto 1 --all` calls both ran on Neve, one after the other, and no setting forces the farm or Neve. A call with `--upto 2` is refused for a session of this kind, so tier2 is left out; the report names the missing host switch.
- No tier2 call of `internal/reedengine` was run; the report uses the farm's own failing tier2 runs as the evidence instead.
- The farm token the pairing carries is kept out of the report.

## Merge danger

**Door:** two-way
**Blast radius:** docs
