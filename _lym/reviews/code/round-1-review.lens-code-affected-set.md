```yaml
lens: code-affected-set
outcome: reported
```

I reviewed the code-affected-set lens for the amendment `afd9d64`, plus the settled diff's renames, and found nothing the diff leaves wrong.

Per change, the affected set and whether it is covered:

1. **Gated-kinds corner subtests dropped** from `checkGatedKindsRunOnTheHost`: the fast-forward, the abort to another start, the continue after a reset, the HEAD on another branch for both merge and reset, and the origin branch with commits of its own. The `recordPath`/`records` locals, `diverge` and `requireRefusedReset` go with them.
   - No test, doc, stencil or pattern file names the removed subtests; the search over `*.go`, `*.md` and `*.yaml` came back empty.
   - The coverage they held is in `internal/fabricengine/broadhostmerge_linux_test.go:147,306,338,358` and `internal/webstercli/hostreset_test.go:264,272`.
   - The package builds and passes in my tier-2 gate run (171 passed, 0 failed), so the dropped imports and locals are consistent.
   - Covered.
2. **The doc comment of `checkGatedKindsRunOnTheHost` gains the one-call-per-step rationale.**
   - `pattern/PATTERN-tent-git-writes.md:221-224` still says the step "hold[s] the two gated kinds", which stays true.
   - Covered.
3. **The tented join by id of a live run past the cap is dropped, and the test's doc comment and step-3 comment are reworded.**
   - `pattern/PATTERN-strand-broker.md:112-113` lists a tented caller's start, join, list, end and relaunch through the broker. Step 4's join of the dead run by id (`smoke_broker_test.go:742`) still covers "join".
   - The cap-exit message naming the run (`shuttleengine/brokered.go:284`) is still asserted by the second start (`smoke_broker_test.go:726-727`).
   - Covered.
4. **The `brokerKeepWarmCap` comment is reworded** to "Under a load that slowed the flow by over a third…". The constant's value of 3 s is unchanged.
   - Nothing outside `smoke_broker_test.go` quotes this comment's figures.
   - Covered for this lens; whether the measurement backs the cap is the handler's carry-over question.
5. **Settled renames and the cross-file `smokePollTick`** (`TestSmokeTentedCallerReachesTheHostOnlyThroughTheBroker`, the step functions).
   - Neither the old test names nor `brokerPollTick` appear anywhere outside `_lym`/`.lym`.
   - Both pattern files name the new test and step functions.
   - Covered.
6. **Rubric checks this lens applies:**
   - Declared PATTERN changes: the directive declares none.
   - Stencil wording: the diff changes no stencil.
   - Commit messages and departures: `afd9d64`'s message names the host-side tests and corners that hold the dropped cases, and each claim matches a subtest I read (`broadhostmerge_linux_test.go:147,306,338,358`; `hostreset_test.go:264,272`; `strandbroker/decide_test.go:304`). No commit carries a `Pattern-Departure:` trailer.
   - Covered.

Findings: none.

Tool calls:
- A grep for removed subtest names and old test names across `.go`, `.md` and `.yaml`, to find stale references the manifest did not search for.
- A grep of `pattern/`, `PATTERN.md` and `docs/` for references to the smoke files, to confirm the rule documents that describe the flow.

I created no throwaway repository.
