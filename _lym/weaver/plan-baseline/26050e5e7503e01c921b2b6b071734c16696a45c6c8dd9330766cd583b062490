# Card 7 — root-usage-limit-flow

**Create:**
- `plan:internal/shuttleengine#TestUsageLimitFlow_HoldSwitchOrDeclineThenSend` -> `func TestUsageLimitFlow_HoldSwitchOrDeclineThenSend(t *testing.T)`

**Uses:**
- `internal/shuttleengine#newFixture`
- `internal/shuttleengine#skillReed`
- `internal/shuttleengine#switchFakeEngine`
- `internal/shuttleengine#limitWaitEngine`
- `internal/shuttleengine#Runner.Start`
- `internal/shuttleengine#Run.Wait`
- `internal/shuttleengine#Run.Send`

**After:**
- `4-root-limit-rule`
- `5-root-session-flow`

**Intent:**
Add the usage-limit flow (D5) to `internal/shuttleengine/flow_test.go`, the `tier0` file card 5 created.

`TestUsageLimitFlow_HoldSwitchOrDeclineThenSend` is a table of two rows over one scripted usage-limited turn end:
the engine's switch moves the worktree, and the session is relaunched in the run;
the switch moves nothing, and the run waits the limit out to its scripted reset.
Each row then sends again with `Run.Send` and waits to the next turn end.
It asserts the `Result`, the run record's launch after the switch, and the reed calls the rig records: the relaunch in one row, the re-sent text after the reset in the other.
It drives the `limitAsksSwitch` and `limitActionOf` wiring card 4 extracted.
It runs in about one second of one `tier0` run.
