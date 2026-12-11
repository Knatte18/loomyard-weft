# Report the sessions, mail and dobby bug hunt

Adds `docs/research/bug-hunt-sessions.md`, a read-only hunt for faults no test caught in `internal/reedengine`, `shuttleengine`, `shuttlecli`, `creelengine`, `creelcli`, `orchengine`, `orchcli`, `dobbyengine`, `autonomyengine` and `beamcli`.
It also adds the report's entry to the bug-hunt section of `docs/research/README.md`.
No code changes.

The twelve most harmful faults, each confirmed by reading the code, are filed as bug notes.
The most harmful:
- a board-tidy notice that finds no orch aborts every dobby tick, skipping beam landings and the autonomy tick;
- whole-record saves of `run.json` revert a stop, a set-aside mark or a usage-limit wait written by another process;
- a cross-hub creel reply is accepted from any strand of the receiving hub;
- a beam whose parent another machine owns never lands after the adopt its notice asks for.

The report also lists the faults left unfiled with why each was left, the places read and found sound, and the files not read.

## Design decisions

- The launch-script path fault in `internal/reedengine/panebin.go`, a strand GUID read from `reed.json` unchecked, is listed but not filed.
  A change being landed at the time of the hunt adds the check.
- The surface launch in `UpdateStrand`, which skips the revival rewrite, is left unfiled because the method has no production caller.

## Merge danger

**Door:** two-way
**Blast radius:** docs
