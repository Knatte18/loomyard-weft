no findings

F2: `authoredByOther` appears nowhere now; `untrustedFor` survives only in `internal/hubissues`.
F3: every `internal/beamcli` test file that writes the board also calls `InstallReplay`; the grep counts calls per file, not per test function.
F1 has a single request literal as its premise, so no search was run.

Calls made: a grep for both helper names across Go files, and a grep of `internal/beamcli` test files for board-writing calls with their `InstallReplay` counts.
