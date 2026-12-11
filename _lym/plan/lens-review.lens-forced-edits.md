```yaml
lens: forced-edits
outcome: reported
```

Task: forced-edits review of the plan in `/home/knatte/Code/loomyard-LYMHUB/tented-verbs-via-broker/_lym/plan`.

**Findings**

- **MEDIUM — card 10 (and cards 2 and 8): self-removal lines that tented agents run hit card 10's new `--detach` refusal, and no card handles them.**
  Card 10's `removeCmd` refuses `--detach` inside a tent. Two commands that lym itself composes run exactly that verb from inside a tented strand:
  - `lym shuttle open`'s self-remove line, `internal/shuttleengine/open.go:115`: `lym reed remove --name $LYM_STRAND_NAME --detach`.
  - Loom's driver teardown, `internal/loomcli/driverprompt.go:160` (`driverTeardownCommand` ends in `lym reed remove --name <driver> --detach`).
  Inside a tent both now refuse, naming the host shell, which an agent can't reach. Card 2's `Open` and card 8's driver start leave them as they are, and no card says how such a strand ends instead. Under D4, a strand ending itself is outside a task strand's `end` scope.
  Fix: a card (2 for the open line, 8 for the driver teardown) names the tented way to end the strand, or states that the strand is left to its starter's `end` or the orch's. The refusal's message should name that same way forward, not the host shell.
- **LOW — card 10: `orchCLI.statusCmd` is listed under `Uses`, but the Intent changes its text.**
  The Intent says the restart failure's way forward, `lym beam start`, is "now named as a host-shell step". That message is the literal inside `internal/orchcli#orchCLI.statusCmd`'s RunE (`internal/orchcli/status.go`, the "the watcher is dead and could not be restarted" text).
  Fix: move `internal/orchcli#orchCLI.statusCmd` to `Edit`, or drop the wording claim and let the `NoBrokerRequest` error carry the host shell.
- **LOW — card 10: `orchcli.BeamUp` and `BeamDown` call `wireCLI` directly, not `commandOf`, so they never reach `wireTented`.**
  Their callers are `internal/beamcli/cli.go:428` and `:533`. Inside a tent, `lym beam start` and `lym beam stop` still build an in-process reed. Card 11's note on unrouted sites leaves out these two and beamcli's `reedcli.DownReport` path (`internal/beamcli/hubstop.go:66`).
  Fix: add them to card 11's note.
- **LOW — card 11: the `docs/overview.md` reed rows card 11 rewrites keep a sentence card 10 makes wrong inside a tent.**
  `docs/overview.md:2647` says `lym reed remove --name <name> --detach` removes a strand from inside itself, and card 10 refuses that in a tent. Card 11 should state the tented refusal there, or the routed form.
- **LOW — card 10: `internal/reedcli/cli.go`'s file header comment (lines 1-7) describes the pre-run's skip list only.**
  Card 10 adds an in-tent refusal ahead of that early return and an in-tent `wireTented` path, so the header goes stale. Card 10 lists only `internal/reedcli#Command`; it should name the header comment in its Intent.
- **LOW — card 10: way-forward texts that name `lym reed remove --name <strand>` for a strand the caller did not start now get the broker's scope refusal from a tented task.**
  Sites: `internal/seatengine/engine.go:391`, `internal/reedengine/strand.go:97/100/103/239`, `internal/loomengine/partsplan.go:41`. Card 10 says a scope refusal comes back from the broker, but it doesn't name these texts. Most run on the host inside a step runner; `partsplan.go:41` is the one most likely read by a tented agent.

**Tool calls**
1. `go list -deps` of creelcli, shuttleengines and strandbroker, the import allowlist tests, the `reedengine.StrandStatus` fields and `orchroute.ReadingOf`: to confirm reedcli can import creelcli without a cycle and that `DownPaneDead` in `Down` feeds `ReadingOf`. My context lacked these. No finding came of it.
2. A grep for `reed remove --name` / `--detach` callers and beamcli's orchcli/reedcli calls: to find the callers card 10's new `--detach` refusal and `wireTented` placement force edits on. My context lacked them.
