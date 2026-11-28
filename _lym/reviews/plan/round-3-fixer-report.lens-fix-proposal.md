```yaml
lens: fix-proposal
outcome: reported
```

Lens fix-proposal: I challenged the F21 proposal the fixer carried out in cards 7 and 9, and found 3 MEDIUM and 2 LOW findings. In several places the fix makes a test closure re-implement private `loomcli` code, which is itself a stand-in under `PATTERN-test-stand-ins`.

1. **MEDIUM.** Changed text: card 7 Tests, "Ledger landings, the backstop's `WriteLanding` and `LandLocally` included, are written through `runpusher.RecordLanding` on `runpusher.ParentTarget`".
   - Summary: `queueHub`'s `LandLocally` is not the production seam. It is a hand-written cut-down copy of `loomcli`'s `landLocally`, so the pattern violation stays and the ledger rows test the closure, not the landing.
   - Evidence: `internal/loomcli/landingdeps.go:927-943`. In production `landLocally` runs `recordHeldLanding`, which commits the status records under the pair push lock and keeps an earlier held records commit. It then runs `markPushNow` and restarts the pair pusher.
   - `runpusher.RecordLanding` (`internal/runpusher/parent.go:716-733`) does something different: "A landing of a run already recorded replaces it."
   - Concrete case: card 7 line 100 says `LandLocally` "keeps one that does". Card 9's row says each member's own Finalize hands its landing commit to `LandLocally` after the leader wrote its ledger landing. With the test closure, that call replaces the leader's landing and its records commit. Production keeps the held one, so the test passes on behaviour production does not have, or fails on behaviour production does have.

2. **MEDIUM.** Changed text: card 9 Tests, "`RecordsToHold` reads the member's held records commit from the ledger through `pushledger.Read` in `queueHub`'s closure".
   - Summary: production `RecordsToHold` is `oldestHeldRecords`, which also checks ancestry and the upstream. The closure re-implements part of a private `loomcli` function, which is a stand-in for `loomcli`.
   - Evidence: `internal/loomcli/landingdeps.go:993-1021`. After `pushledger.Read` it checks `IsAncestor(earlier, records)`, reads the records branch's upstream, and returns `records` when origin already holds the earlier commit.
   - Concrete case: a member whose earlier held records commit is already on origin. Production returns `records`; the closure, reading the ledger alone, returns the earlier commit.

3. **MEDIUM.** Changed text: card 7 Tests, "`MergesClean` and the `Backstop` seams as `landingDeps` fills them".
   - Summary: `landingDeps` is unexported in `internal/loomcli`, so `package landingshed_test` cannot call it and has to re-write the fills by hand.
   - Evidence: card 7 line 67 describes `UpstreamLacks`'s upstream-state rules. A parent with no upstream lacks every commit, one whose tracking ref was pruned lacks none, and neither returns the ref read's error. That logic, copied into a test closure, is behaviour simulating `loomcli`.
   - The pattern's own way out is "When it cannot, the test belongs in that module". The proposal's alternative of a `loomcli` tier1 test applies here, not just to the `PullRequest.Mode` rows.

4. **LOW.** Changed text: card 7 Tests, "Ledger landings ... are written through `runpusher.RecordLanding`".
   - Summary: `runpusher.RecordLanding` calls `RestartPusher(... Start(parent) ...)`, so every ledger write in these tier1 tests starts or wakes the parent pair's real pusher process. The card says nothing about how a test keeps that pusher from running, pushing, or outliving the test.
   - Evidence: `internal/runpusher/parent.go:731`.
   - Unverified: whether `hubforge` hubs or `testmain_integration_test.go` already disable the pusher.

5. **LOW.** Changed text: card 7 row "a run whose `beam.pull_request` read fails, its task setting file made unreadable".
   - Summary: it is unverified that `dobbyengine.LookupWithSource`, through `configengine`, returns an error for an unreadable file rather than reading it as absent. If it reads it as absent, the row gets the template's value and the run joins the queue.
   - Evidence: `internal/dobbyengine/tasksetting.go:90-98` shows only the walk over `configengine.Dirs`. I did not read how a load treats an unreadable file.
   - Also unstated: the `trail` row still goes on to a pull-request landing, which needs the `Origin` and `API` seams. The row does not name GitHub's fake (`prkit`), which card 9 names for its own pull-request row.

Calls made:
- Read `internal/loomcli/landingdeps.go`'s `writeLedgerLanding` and `oldestHeldRecords`: my context held `landLocally` but not these two fills, which the proposal replaces.
- Read `internal/runpusher/parent.go:705-760`: my context held only the signature of `RecordLanding`, not whether it keeps or replaces a standing landing, or whether it starts the pusher.
