```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens, tracing the diff's changes to the record's decisions and added entries.

**Per change → decision (plan card)**

| Change | Traces to |
|---|---|
| `creelengine` `Client.Broker`, retry, `unknownVerbText`, tests, doc | D1, D3 (card 1) |
| `shuttleengine` `brokered.go`, attach, start, open, stop and wait branches, tests, doc | D5, D6, added "joins only running runs" (card 2) |
| Move to `paneinputs.go` and `shellnudge.go`, ratchet entries, tripwire entries | forced by card 2; `Pattern-Departure:` trailer covers the join verdict |
| `strandbroker` client, `strand.json`, `creelcli.BrokerDial`, `brokerrun.go` probe and start, gate-verdict constants | D3, D5, added "run strand" (card 3) |
| `shuttleengines.Access`, import allowlist | D6, D8 (card 4) |
| `shuttlecli` seam and `join`, gate fixer rig and empty owner | D5, D6 (card 5) |
| `battencli`, `weavercli`, `burlercli` seam and burler refusal | D6 (card 6) |
| `webstercli` seam, tented run, standalone refusal | D5, D6, added "webster keys" (card 7) |
| `loomcli` tented step, start, resume, tackler, arbiter; `shedarbiter` `Brokered` | D5, D6, added "joined driver" and "no rulings again" (card 8) |
| Parent post resolved by the daemon, `orchroute.ParentOf`, tented `Live` | D6 (card 9) |
| `reedcli`, `areacli`, `orchcli` routing and refusals | D6, added "list, status, remove" (card 10) |
| tmux test, `TestMain` helper, `PATTERN.md`, background file, overview | card 11 |
| Default engine on a brokered start; `shuttleSpecOf` sets no `Parent` | D5, fixes card 11's test forced |
| Format commit, `tiergate` ordering commit | forced by gates |

No change is unrequested.

**Per decision → changes**

- D1: the retry step (card 1).
- D3: the client call and the broker client (cards 1, 3).
- D5: join, kinds and `join` verb (cards 2, 3, 5, 7, 8). Its end-to-end acceptance check is incomplete (finding 1).
- D6: seam, routing and refusals (cards 4–10). The unrouted builders are deferred by the plan, and the board note card 11 asks for exists (`tented-reed-builders-unrouted`).
- D8: the seam's untented branch (card 4).
- All the `Added after Discussion` entries are built.

**Findings**

1. **MEDIUM, scope** — `internal/creelcli/smoke_broker_test.go`, step 5 of `TestSmokeTentedCallerReachesReedOnlyThroughTheBroker`.
   - The test runs `lym loom step` without `--until-stop`. `tentedStep` (`internal/loomcli/tented.go`) refuses that with `NoBrokerRequest` before it calls `RunKind`.
   - The expected `"ok":false` and exit 1 therefore come from a local refusal, and no gated kind ever reaches the broker.
   - Card 11 step 5 and the overview's "Tests" decision require the host runner's failed result to be read from `list`. The `--until-stop` flag defaults to false (`internal/shedverbs/step.go:446`).
   - The test's doc comment ("a gated kind's failure is read from the recorded result") is false.
   - Fix: pass `--until-stop`, and assert something only the host runner's recorded envelope carries, such as the broker run directory holding a `loom-step` result.

2. **MEDIUM, scope** — `internal/creelcli/smoke_broker_test.go`, steps 2 and 8.
   - Step 2 never asserts the run's reed parent. Card 11 step 2 and the record's acceptance criterion ("its run's parent unchanged") both require it, and the diff changed exactly this by dropping `Parent` in `shuttleSpecOf` (`internal/loomcli/brokerrun.go:419`).
   - Card 11 step 8 requires the sibling's pane to stay "alive and bound", but only `paneAlive` is checked. A cleared `paneId` that is never rebound would pass.

**Tool calls**

- One: `lym board list` plus a grep for `noLiveDriverMessage`. The manifest held neither the board note card 11 files nor the host-side resume refusal text card 8 refers to.
- No throwaway repositories created.
