```yaml
lens: code-affected-set
outcome: reported
```

Lens: code-affected-set, covering what the diff forces outside the lines it touches.

**Affected sets, by change**

| Change | Set found | Covered? |
|---|---|---|
| Farm routing in `runGreenAware` | every caller of `runTest`: `gate test`, `RunGate` (adopt), red-first | **no**, red-first (F1) |
| `phaseSlots` now also set for a farm wait | `answerRunGoing`, phase string | **no** (F2) |
| One farm at a time | `farmlisten` and `gatecli` docs, `docs/overview.md`, `TestRun`, `farm listen` help | **no**, help text (F3) |
| New raw git site and run-bound methods | `checkedCallPinnedRawSites`, `gitrepoPinnedRunBoundMethods` | updated, but no trailer (F7) |
| `lymfarm run` mode | `cmd/lymfarm`, `farmserve`, test-isolation background | **no**, literal declared twice (F4) |
| Farm-route wording in `gatecli/doc.go` | config-key naming rule | **no** (F5) |
| New farm seams and their tests | test-stand-ins rule | **no** (F6) |
| Farm lease beside the pool lease | `PATTERN-gate-slot` background | **no** (F8) |
| `PrebuildLym` and `identityOf` signatures, `runReport` | callers and tests | yes |
| `gate report` host split and `no_verdict_runs` | help, doc, overview, test | yes |
| `gate status` keys | help, doc, `farmStatusDoc`, tests | yes |
| `Wait.Host`, `RunRecord.Host`, `no-verdict` outcome | `ReadWaits`, `ReadRunRecords`, report, `longWait` | yes |
| Protocol version 2, new frames | tests, `lease` and socket refusals | yes |
| `FarmRAMRootDir` value | no other reader or doc found | yes |
| `gate.farm` config template | `gateslot/template.yaml` comments | yes |
| New waits | `unboundedWaitFiles`, daemon-wakeups background | yes |
| `testOnlyCodeAllowed` entry removed; replaced `TestRun` subtest | guard; `Loosened-Check:` trailer | yes |
| Declared PATTERN changes, `Pattern-Departure:` trailers | none declared, none present | n/a |

**Findings**

**F1. BLOCKING, design.** `internal/gatecli/run.go` `runGreenAware` / `farmroute.go` `farmRoute`
- `lym gate red-first` runs its tiers through `runTest`, so on a hub with a farm up they go to the farm.
- Its `-overlay=<caller temp file>` arg is rendered into the command and never rewritten or sent, so the farm's `go test` has no such file. The overlay's entries also name caller paths.
- The failing run is an ordinary verdict, not a no-verdict, so there is no local rerun. Red-first reads it as unjudged, which blocks the Darn-Write red-first gate whenever a farm is up.
- D16 limits the farm to `lym gate test` tier runs ("nothing else does").
- Evidence: `redfirst.go:197,209` (`runTiers: runTest`), `redfirst.go:304-306` (the overlay arg), `farmroute.go` `farmRoute` (no args or verb check), `farmattempt.go` `farmRunRequest` (only dirs and env values are rewritten).
- I read this from the code and did not run it.

**F2. MEDIUM, design.** `internal/gatecli/farmroute.go` `acquireFarm`
- It sets phase `phaseSlots` while queued on the farm.
- A capped call's front then answers `slot_free: false` with "no gate slot is free yet ... held by <local pool holders>". That list is empty or unrelated, since the wait is on the farm.
- Evidence: `farmroute.go` `acquireFarm`; `detachfront.go` `answerRunGoing` (`phase.State == phaseSlots && pool != nil`).

**F3. LOW, consistency.** `internal/gatecli/farm.go:58,63`
- `lym gate farm listen --help` still says it "holds the connection of every farm that proves it holds the hub's token" and that status shows "its farms".
- The listener now holds one farm and refuses a second. The diff edited this same help text and left both sentences.

**F4. BLOCKING, consistency (`PATTERN-code-conventions`, named constants).** `internal/farmserve/runsession.go` (`runnerMode = "run"`) and `cmd/lymfarm/main.go` (`runMode = "run"`)
- The one mode word the server passes and the program matches is declared twice. A rename of either breaks every farm run.

**F5. BLOCKING, consistency (`PATTERN-config-key-names`).** `internal/gatecli/doc.go`, Slots/Farm passage
- "its tier counts with `go-json` and sets neither `shared_build` nor `memory_mb`" names two config keys without their full form (`gate.tiers.<tier>.…`).

**F6. BLOCKING, design (`PATTERN-test-stand-ins`).**
- `internal/gatecli/farmattempt_test.go` `scriptedLease` and `farmroute_test.go` `trackedLease` fake `farmLease`, which production fills from `gateslot.FarmLease`. The fake scripts that module's results and refusals.
- `internal/farmlisten/relay_test.go` and `socket_test.go` script the farm end, which is `farmserve`'s behaviour. `farmserve/runsession_integration_linux_test.go` `connectCaller` scripts the caller end.
- The rule says an interface the module declares does not make its fake the module's own.
- Conflict to note: plan cards 8, 9 and 11 ask for these fakes, and the decision record says tests drive the server and listener for real. The constraint wins over the plan.
- The `farmTree` fake is not part of this finding, since `gatecli` itself fills that seam.

**F7. MEDIUM, consistency (rubric "Loosened checks").** `cmd/lym/checkedcall_test.go:36`
- The pinned raw-git count for `internal/gitrepo` goes from 4 to 5, and no commit in the range carries a `Loosened-Check:` trailer for it.
- Plan card 2 asks for the new site, so the missing trailer is the only gap.

**F8. LOW, consistency.** `pattern/PATTERN-gate-slot.md`, Gate slot
- It still lists only local places a gate test may run, and says the hub never runs more at once than its configured count.
- Tier tests now also run under a farm lease, and the count holds per machine, as the decision record's Constraints say. The background was not updated.

**Tool calls**
1. Grep of docs, contracts and plugins for farm, report and status text: the manifest held no repo-wide search.
2. Grep of `redfirst.go` and `runTest` callers, plus `detachfront.go` `answerRunGoing`: callers one hop beyond the changed route and phase.
3. `redfirst.go` run loop and judgement: needed to confirm how a farm failure reads.
4. Grep of the gate config template, `config.go` and `cli.go` for farm text: docs of the changed behaviour not in the manifest.
