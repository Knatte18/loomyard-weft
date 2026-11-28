```yaml
lens: fix-claims
outcome: reported
```

Checked the claims the fix added or rewrote, in cards 7, 9 and 10, against the code at HEAD.

**Claims that hold:**
- `newFinalizeAt` builds its deps from `landingshed.NewTestDeps`. Those deps hold literal reads for parent tips, `TaskHead` (`"task-head"`) and `HoldsWork` (false) (`publish_test.go`, around line 96).
- `resolutionShuttle` returns a `*shedfake.MergeShuttle`, and `MergeShuttle` has a `DuringRun` hook.
- `trail` is a valid `beam.pull_request` value (`beamsetting.PullRequestTrail`).
- loomcli's `pullRequestModeSeam` reads the value through `hubgeom.TaskSettingChain` and `dobbyengine.LookupPullRequest`, as the card says.
- These symbols exist with the shapes the card uses: `configengine.Set`, `shedrun.RecordLandedCommit`, `pushledger.Read(hubPath, key)` and `runpusher.RecordLanding` (which writes through `pushledger.Update`).
- `LookupWithSource` returns an error when a settings file fails to read, so an unreadable task setting file makes the lookup fail.

**Findings:**

- **MEDIUM** — card 9: "`RecordsToHold` reads the member's held records commit from the ledger through `pushledger.Read` in `queueHub`'s closure."
  This closure is a hand-written copy of part of loomcli's `oldestHeldRecords`, which is exactly the kind of stand-in `PATTERN-test-stand-ins` bars.
  Evidence: `internal/loomcli/landingdeps.go:993-1018`. The real seam reads the ledger, then checks that the held commit is an ancestor of `records` and checks it against the records branch's upstream; it returns `records` when either check fails. A closure that only reads the ledger answers differently from the real seam, so card 9's text is wrong where it claims to model it.

- **LOW** — card 7: "Ledger landings, the backstop's `WriteLanding` and `LandLocally` included, are written through `runpusher.RecordLanding`."
  `LandLocally(tip)` takes only a tip, but `RecordLanding` needs a whole `pushledger.Landing`, records commit included. The card does not say where `queueHub` gets that records commit from.
  Evidence: `internal/loomcli/landingdeps.go:927-944`. In production, `landLocally` commits the status records and then picks the records commit through `recordHeldLanding`.

Further tool calls:
- `newTestDeps` fields, the `resolutionShuttle` signature, `configengine.Set`, `RecordLandedCommit` and the `beamsetting` values: my context held only the names, not these definitions.
- `LookupWithSource`'s error path and the body of `runpusher.RecordLanding`: these decide whether the failures and ledger writes the card claims are possible.
- `oldestHeldRecords` and `ownTaskSetting`: my context held only the name `oldestHeldRecords`, which card 9 cites as the production `RecordsToHold`.
