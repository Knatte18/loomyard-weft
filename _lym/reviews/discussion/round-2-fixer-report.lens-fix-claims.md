```yaml
lens: fix-claims
outcome: reported
```

fix-claims lens: I checked each claim the fix added or rewrote against the code at HEAD.

**[MEDIUM] D2, `The notice stamp` sub-bullet: the verify-budget notice is cited at the wrong site and with the wrong wrapper.**
- Changed text: "the verify-budget notice posts unstamped through `orchcli.NotifyParent` with `loomcore.ParentNoticeLine` (`internal/loomcli/wiring.go:960`)".
- What the code shows: the verify-budget notice is built in `treeScopeSettings` and posts through `orchcli.NotifyParent(location, loomProgram, fmt.Sprintf("loom %s: %s", location.WorktreeName, line))` (`internal/loomcli/darnwiring.go:316-317`).
- It does not go through `loomcore.ParentNoticeLine`. The `notifystamp` budget step drives `c.treeScopeSettings(pair)` and `budget.Notify` (`internal/loomcli/notifystamp_integration_test.go:154,160`).
- `wiring.go:960` is a different seam: the `NotifyParent` field of a webster-side deps struct.
- The conclusion still holds, since that notice is unstamped. The site and the wrapper are wrong; both came from the reviewer's proposed text.

**[LOW] D4 `stencilpins` step: one cited line is off.**
- Changed text: "(`internal/loomcli/arm.go:720,731`; ...)".
- `seedAndCommitBootstrap` is at `arm.go:720`, but `c.reed.Up()` is at `arm.go:733`, not 731 (grep of `arm.go`).
- This came from the reviewer's proposed text.

**[LOW] D4 `stencilpins` step: its claim holds only in a state the record never places it in.**
- Changed text: "drops the run's status file and enters through `lym loom step`, whose bootstrap seeds and writes the pins before reed Up refuses".
- The heal step is placed ("right after the step that refuses with the bootstrap kind"), but the stencilpins step has no position in `TestLoomVerbsOverABadReedPair`.
- The flow's last step leaves a seed with the wrong parent (`smoke_prebootstrap_integration_test.go:368-378`). There the bootstrap refuses with the `unseeded` kind and writes no pins, so a step placed after it falsifies the claim.
- An arras seed with no stored record also refuses before the seed (`refuseMissingStoredRecord`, `sharedbootstrap.go:140-142`).
- The claim holds only if the step goes before the wrong-parent step, in a tapestry-seeded state.

Checked and holding:
- The `report.go` `--slug` filter runs before the `latest` loop.
- `review.go:291-295`, the `keepAssistReports` site.
- `auditFixRound` does no I/O.
- The `fix_test.go:315` row.
- No `tier1` family uses `providerlessHubRegistration` or `badReedUpRegistration`.
- The broker rows need an unseeded pair, and the broker test sets `PATH` and `XDG_STATE_HOME`.
- `drivewiring.go:207` and `prepush.go:207` call `NotifyParentHalt`.
- `stencilpins_test.go` holds `editInstalledStencil` and `TestResumeVerb_NamesStencilsChangedSinceTheRunStarted`.

I created no throwaway repositories.

Tool calls beyond context:
1. Grep of `arm.go`, `fix.go` and `report.go`, plus an `arm.go` span: to check the cited line numbers and the pre-bootstrap refusals.
2. `smoke_prebootstrap_integration_test.go:310-400`: the flow's later steps, to check where the heal and stencil steps can go.
3. `wiring.go:935-954` and a grep of loomcli's `NotifyParent` callers: to find out what `wiring.go:960` is.
4. Grep of `notifystamp_integration_test.go` and `wiring.go:915-925`: to find which seam the budget step drives.
5. `treeScopeSettings` and `darnwiring.go:310-320`: to trace the verify-budget notice's call.
