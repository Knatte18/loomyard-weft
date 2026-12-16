```yaml
lens: walkthrough
outcome: reported
```

Lens: walkthrough. I ran each decision end to end on one concrete case.

**Decisions walked**

- D1, case `lym sandbox lyt board list` from a tented `ly` task strand: the client sends a typed request, the daemon runs the child and the answer is relayed. Purpose met. Run untented, the same verb judges admission on the environment's strand name rather than on placement, which the record accepts as no boundary.
- D2, case a tented strand `ly:<slug>:…` asking about target `lyt`: `Place` resolves it through the pane and identity record on `ly`'s reed server, then `sandboxhub.Permits(placed, "lyt", recordedSandboxes)` reads `ly`'s `creel.sandbox_hubs`. Purpose met.
- D3 `board upsert` / `promote` / `set-status`, case a new task upserted into `lyt`: the child carries `LYM_STRAND_NAME`=caller, `boardcli.sessionOf` gives the sandbox check, and `checkTaskCreation` passes through `sandboxOwnerRun`. Purpose met.
- D3 `tender pause <slug>`: `refuseOutsideOwnReach` refuses, then the sandbox check passes it (`internal/tendercli/cli.go:84-93`). Purpose met.
- D3 `drift defer <slug>`, case: the caller asks to defer a `lyt` run's drift. The child's `callerBy` passes the caller's strand name to `checkParentCaller`. That name is neither an orch on the run's chain nor its parent, and no sandbox check exists there, so the call is always refused. **Purpose not met.**
- D3 `loom resume <slug>`, case: a halted `lyt` run with no driver. The child spawns `lym loom drive` detached with the inherited environment, so the driver carries the caller's `LYM_STRAND_NAME` for the rest of the run. **Purpose not fully met.**
- D4, cases `config shuttle --set tenting=false --layer default`, `config gate --set tiers…`, `config env --set …` and `config creel …`: all refused before the child runs, and `coveringCategory` already gives a path its key's category. Purpose met.
- D5, case a sandbox in state n/a with a `board upsert`: refused; `tenting=true` alone is admitted. Purpose met.
- D6, case `records <slug> .lym/logs/<file>`: the code worktree's `.lym` is itself a link to `<task>-weft/.lym`, and an `os.Root` opened at that link resolves it. The file reads, and listing both roots works. Purpose met.
- D7, case a `board upsert` child: it runs in the prime with the `LYM_` variables removed and the strand name set, and the guards read the name through `os.Getenv(agentname.StrandNameEnv)`. Purpose met for the synchronous child. The detached grandchild is covered under D3 `loom resume` above.

**Findings**

1. **MEDIUM**, class `design`, location `_lym/discussion/decision-record.md` D3, `drift defer` row.
   - D3 admits `drift defer <slug>`, but the child's own caller check refuses every caller D2 admits. The row can never succeed, and the entry asks for `lym drift defer`.
   - Evidence: `internal/driftcli/amend.go` `callerBy` and `checkParentCaller` admit only an empty strand name, an orch on the chain above, or the run's parent, and they have no sandbox check. `internal/driftcli/doc.go:43-50` says the same.
   - D7 sets the strand name to the placed caller, a task strand of another hub, so the check refuses it.
   - Fix: either extend drift's caller check with the `sandboxhub.RunMayWrite` permit, as commit `e1fe472e8` did for tender, or drop the row and the entry's claim.
2. **MEDIUM**, class `design`, location `_lym/discussion/decision-record.md` D3 (`loom resume`) and D7.
   - A `loom resume` that spawns a driver hands the caller's strand name to a detached `lym loom drive`, which lives for the rest of the sandbox run. D7's "the child runs on to its end" and its claim that the strand name serves the child's guards say nothing about this.
   - Evidence: `internal/loomcli/drivewiring.go` `spawnDetachedDrive` builds `exec.Command(exe, "loom", "drive")` with no `Env`, so the driver inherits the child's environment.
   - Effect: `internal/hubevents/event.go:139` `ActorFromEnv` stamps every hub event the driver records with the foreign caller. Strand-keyed reads such as `shuttleengines.KeepWarm` and `CodeRunConfinement`'s account lookup resolve against a strand the sandbox's reed does not hold.
   - D3 also says `loom resume` relaunches the driver "through the sandbox's own reed". The Go driver is a detached process; only the status pane goes through reed.
   - Fix: D7 states that a spawn path the child takes clears the strand name, for example by having `loom resume` drop `LYM_STRAND_NAME` before `spawnDetachedDrive`. Or D7 states the strand name's reach into detached descendants as a bound. And D3's reed wording is corrected.

I created no throwaway repository.

**Tool calls**
- Grep of `EnvScrub` and `hubevents/event.go` `ActorFromEnv`: my context had not shown how a detached driver's strand name is used.
- Read of `configengine.coveringCategory` and a grep for the set parser: my context had not shown how D4's path rule is already implemented.
- Read of `configcli.parseSetFlags` and the `battenshed` categories: to check D4's walkthrough of a classified key's path.
