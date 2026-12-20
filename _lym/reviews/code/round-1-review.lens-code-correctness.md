```yaml
lens: code-correctness
outcome: reported
```

code-correctness lens: I traced each function and branch the diff adds or changes with a concrete input.

**Cases run:**
- **`startOwnUserServer`, the peer record fails to read.** `unitStartsOf` returns a failed outcome, which the function returns as is. Same as before the diff. Correct.
- **`startOwnUserServer`, zero Record** (Mode empty, Peers nil). `slices.ContainsFunc` on a nil slice gives false, and the mode check gives nil. Correct.
- **`startOwnUserServer`, own-user mode with serving on and Peers nil.** `acceptsWork` is false, so it returns nil, the outcome the Goal asks for. Correct.
- **`startOwnUserServer`, own-user mode with serving on and one peer whose `Hubs` is empty** (the Neve case). It returns nil and runs no `starts.OwnUserServer`, so no probe runs. Correct.
- **`startOwnUserServer`, own-user mode with serving on, one peer without hubs and a second peer with one hub.** `ContainsFunc` finds the second peer, so it goes on to `OwnUserServer` as before. Correct.
- **`startOwnUserServer`, own-user mode with serving off and a hub accepted.** The serving check returns nil. Correct.
- **`startOwnUserServer`, own-user mode with serving on, no accepted hub and a server already active from an earlier start.** It returns nil, so the result drops the old `running` outcome and leaves the server running. That fits the nil contract in the doc comment, and no state is left inconsistent. Correct.
- **`startOwnUserServer`, `d.units()` or `d.stateDir()` fails on a machine that accepts no hub.** `unitStartsOf` runs before the new check, so the result still shows a `failed` farm_server for a part the machine does not use. The exit code is unchanged. Not correct against Goal bullet 2. See finding 1.
- **`serveOwnUser` helper, no origins.** It writes one peer with `Hubs` nil through `farmkit.WriteSenderRecord`, then turns own-user serving on. The record holds an approved peer with no accepted hub. Correct.
- **`serveOwnUser` helper, `farmkit.Origin`.** The peer gets one accepted hub, so the start rows still reach `OwnUserServer`. Correct.
- **Row `APeerWithNoAcceptedHubStartsNone`.** The unit is `enabled-inactive` and loaded. Before the diff this reached `ownUserServes`, which finds no pid file, and then the default `probeOwnUser` with the test's lym path. That gives a non-empty outcome, so the row would have failed before the fix. After the fix the outcome is "" and no unit starts. The row fails for the reason its name gives. Correct.
- **Row `ServingTurnedOffStartsNone`.** A hub is now accepted, so the nil comes from serving off alone, as the name says. Correct.
- **Row `AnUnreadablePidFileFailsTheFarmServerAndStartsNoUnit`.** A hub is accepted, so it reaches `ownUserServes` and fails reading the pid file, as before. Correct.
- **Row `AnActiveFarmServerUnitReadsRunningAndIsNotStarted`.** A hub is accepted and the unit is active, so it reads `running`. Correct.

**Findings:**

1. LOW, class `design`. Location: `internal/machinecli/farmserver.go:31-37`, `startOwnUserServer`. The check that the machine serves this way runs after `unitStartsOf`. A failure to resolve the units directory or the state directory is still reported as a `failed` farm_server on a machine that serves no peer's hub. That is a part the machine does not use, against Goal bullet 2. The fix is to test the record's mode, serving switch and accepted hubs right after the record is read, before resolving the units and state dir. The peer record has to be read first, so its read failure stays as it is. Evidence: `farmserver.go:31` calls `unitStartsOf` before the new `acceptsWork` check at :35-36. `farmserver.go:87-94` resolves `d.units()` and `d.stateDir()` inside `unitStartsOf`. `cli.go:161-168` defines those resolvers, which can fail. These resolvers rarely fail and the same failure would also hit the peer service, hence LOW.

No other correctness defect in the changed code.

Tool calls:
- grep of `internal/machinecli/cli.go` deps and `lymnet/farmserve/units.go` `UserUnitsOf`: to learn what `d.units`/`d.stateDir` can fail on. My context held only their call sites in `unitStartsOf`.

I created no throwaway repository.
