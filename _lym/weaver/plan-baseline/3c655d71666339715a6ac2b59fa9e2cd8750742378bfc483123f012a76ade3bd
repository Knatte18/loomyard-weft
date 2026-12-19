# Card 8 — root-startup-flow

**Create:**
- `plan:internal/shuttleengine#TestStartupFlow_TrustPromptReadyAndDeath` -> `func TestStartupFlow_TrustPromptReadyAndDeath(t *testing.T)`

**Uses:**
- `internal/shuttleengine#newFixture`
- `internal/shuttleengine#fakeReed`
- `internal/shuttleengine#fakeEngine`
- `internal/shuttleengine#Runner.Start`

**After:**
- `5-root-session-flow`

**Intent:**
Add the startup flow (D5) to `internal/shuttleengine/flow_test.go`, the `tier0` file card 5 created.

`TestStartupFlow_TrustPromptReadyAndDeath` is a table over `fakeEngine.StartupScript` and the reed's scripted panes:
a trust prompt then ready, asserting the dismiss keys the reed received and a started run;
ready at once;
a start whose strand dies once, asserting that it is launched again, as `TestStartup_DiedStartLaunchesAgain` asserts today: a second `AddStrand` call on the reed and a started run whose record names the new strand.
It drives only `Runner.Start` and asserts outcomes, run records and reed calls, so the package's cut card may drop narrow startup tests whose rule a row here holds.
It runs in about one second of one `tier0` run.
