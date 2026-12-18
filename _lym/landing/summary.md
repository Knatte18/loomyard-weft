# Report the second rerun of tented step 3 on cs, sbone and lyt

Adds `docs/research/trial-step3-rer-1b9c97-decisions.md`, the report of a second rerun of step 3 of the third sandbox trial.
The first rerun was refused by a write probe that counted writes into tenter's private home as host writes;
commit `42084e2a7` fixed that probe, and this rerun checks the fix.

The report's outcome:

- No tented start was refused on any hub.
- `sbone` and `lyt` are green: the writer started tented and committed, and the change landed.
  On `lyt`, tier0 passed 33 of 33 tests.
  `sbone` declares no test tier, so no test ran there.
- `cs` is red.
  Its tented drift capture, commit and `dotnet build` passed, but every `dotnet test` failed to start its test host with
  `System.Net.Sockets.SocketException (13): Permission denied`.
  vstest binds a loopback socket, and the shipped agent policy sets `network.local_tcp: deny`.
  The `cs` change did not land, and tenting is off on `cs` again.
- `sbone` and `lyt` keep tenting on.
- The report also records six overruns of the policy's `session_bytes: 16384` budget during the `cs` run;
  the run continued through them, and the report did not find them in the logs it read.

The report's last section lists what was not run: tented tests and drift capture on `sbone`, tented drift capture on `lyt`,
tented test runs an agent started itself, and the repeat run on every hub.

The change also updates the neighbouring research files:

- `docs/research/README.md` indexes the new report and updates the entries for the first rerun and the round-3 trial.
- `docs/research/area-trial-sandboxes-round-3.md` adds the second rerun to its outcome.
- `docs/research/trial-step3-rerun-cs-sbone.md` goes from `open` to `acted-on`, with an outcome that points at the new report.

## To check by hand

- Load during the calls is only partly given, in the report's `## Load` table.
  Rows for the tented starts, the `cs` drift capture, `lyt`'s tier0, `cs`'s verify runs and the commits and landings
  carry no reading taken during the calls, only the readings on either side.
  The report says so in its `## Not run or not shown` section.
  The report should give the load during each call, and it gives it only before and after some of them;
  decide whether the bracketing readings are enough.
- The report cites `tent-local-tcp-blocks-vstest` and `tent-session-bytes-overrun` as filed findings.
  Both are slugs of findings filed outside the repository, so no file in it holds them.

## Merge danger

**Door:** two-way
**Blast radius:** docs
