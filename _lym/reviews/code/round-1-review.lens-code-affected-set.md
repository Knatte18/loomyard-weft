```yaml
lens: code-affected-set
outcome: reported
```

Task: the code-affected-set lens, covering what the diff's changes force outside the lines it touches.

**List: per change, the set found**

| Change | Set found | Covered? |
|---|---|---|
| `rootGauge.pressure(active)`, `trim(shortMB)`, `trimLive(since, shortMB)`, `chooseTrim` | `ramRoot`, `noRoot`, `fakeRoot`, the scheduler, trim tests, `farmserve/doc.go` | Yes |
| Free-space floor and hold text | `floorPressure`, scheduler tests, `gate-farm.md:898`, `farmserve/doc.go` | Yes. The busy refusal still names 4096, which is right with no active runs. |
| `RunResult.cache_fault` | field-name pin, `AttemptFacts`, `farmattempt.go`, both sides' tests | Code yes, comments no (finding 3) |
| `runEnd.farmFault` and the closing line | `closing.go`, `run.go`, `detachfixer.go`, `redfirstdotnet.go`, `verifytree` | Code yes, prose no (finding 3) |
| `verifytree.Result.FarmFault`, `Unjudged()` | `landingshed`, `loomshed`, `websterengine`, `weaverengine`, `webstercli`. All go through `Unjudged()`, `UnjudgedStop()` and `UnjudgedAdvice()`. | Code yes, help text and comments no (findings 2 and 3) |
| `HaltNoFailingRun` for a farm fault | `Transient()`, `handback_test.go`, `landingshed/doc.go`, `gate-farm.md:778` | Yes |
| A pinned call's rerun and budget re-run stay off this machine | `farmdoc.go`, `runFarm` docs, `gate-farm.md`, `python-hub.md`, `typescript-hub.md`, `budgetdoc.go`, `countersdoc.go`, `doc.go`, `tmuxTierRefusal` | No (findings 1 and 4) |
| Integration tests that assert a local rerun | `farmroute_integration_linux_test.go` budget rows, `rerunLocallyAfterTheServerIsCut` | Unaffected as far as I read: the server-cut call passes no `--host`, and I saw no pinned host in the budget rows |
| `runEnd.restoreOnFarm` and `timedHostCaveat` removed | no reader left; label test rewritten | Yes |
| Ways forward without `--host local` | gatecli messages and their tests, `farmdoc.go`, `gate-farm.md` | Yes. `gate-timed-host-spec.md:18` still directs a whole comparison to `--host local`; it is a measurement rule, so I leave its scope to the handler. |
| `lymnet` build-skew causes | `release.go`, `update.go`, `connection.go`, `gate-farm.md:822-825` | Yes |
| PATTERN entries and stencils | `PATTERN-gate-farm`, `-gate-slot`, `-network-module`; no declared changes, no stencil in the diff | No edit forced |
| Commit trailers | three `Root-Cause:` trailers, no `Pattern-Departure:` | Nothing to raise in this lens |

**Findings**

1. **LOW, consistency, `docs/gate-farm.md:626`**
   - **Summary:** the guide still says every budget re-run the farm cannot start, or that ends there with no verdict, runs on this machine. For a call pinned by `--host farm` or `beam.gate_host: farm` it now stays unconfirmed.
   - **Evidence:** `docs/gate-farm.md:626-629`, against `localRerunBar` in `internal/gatecli/farmchoice.go` (new `farmPinned` case) and `rerunOnFarm` in `farmroute.go`. `internal/gatecli/budgetdoc.go:23-25` makes the same unqualified claim.
   - **Fix:** state the exception in both places.

2. **LOW, consistency, `internal/webstercli/verify.go:47`**
   - **Summary:** the `lym webster verify` help lists the failures that judged no code and omits the farm fault, which the verb now refuses the same way. The help's advice is to run the verb again, but the new advice is to wait until the farm takes runs.
   - **Evidence:** `internal/webstercli/verify.go:8-9` and `:47-52`, against `Unjudged()` and `UnjudgedAdvice()` in `internal/verifytree/verify.go`.
   - **Fix:** add the farm fault to the help text and the file comment.

3. **LOW, consistency, `internal/gatecli/doc.go:27`**
   - **Summary:** several comments that enumerate the unjudged or no-verdict causes were not extended, though the diff extended their siblings.
   - **Missing the farm fault:**
     - `internal/gatecli/doc.go:27-29`, the runs that stop no `--stop-on-fail` call
     - `internal/gatecli/doc.go:149-150`, which line closes a call; the farm fault line now outranks both named there
     - the `runWithFixer` comment in `internal/gatecli/detachfixer.go`
     - `internal/loomshed/verifygate.go:102-104`
     - `internal/weaverengine/verify.go:166`
   - **Missing the damaged build cache:**
     - `internal/gatecli/farmattempt.go:528`
     - `internal/gateslot/runlog.go:98`
   - **Fix:** extend each list, or replace it with a pointer to the one that is kept.

4. **LOW, consistency, `docs/python-hub.md:230`**
   - **Summary:** three texts still say a tier with a JUnit file over 32 MiB "runs again on this machine". A pinned call now reruns on a peer. The diff corrected the same sentence in `gate-farm.md` only.
   - **Evidence:** `docs/python-hub.md:230`, `docs/typescript-hub.md:308`, `internal/gatecli/countersdoc.go:48`, against the changed line `docs/gate-farm.md:800`.
   - **Fix:** use the `gate-farm.md` wording in all three.

5. **LOW, consistency, `internal/gatecli/doc.go:191`**
   - **Summary:** the stated reason for refusing a run agent's whole tmux-tier call under `--host farm` is that a no-verdict farm run "may be rerun on this machine". The diff makes that false for `--host farm`. The refusal still holds, but its reason does not.
   - **Evidence:** `internal/gatecli/doc.go:191` and the `tmuxTierRefusal` comment in `internal/gatecli/run.go`, against `runFarm`'s `farmPinned()` branch in `farmroute.go`.
   - **Fix:** give a reason that still holds, such as the tests a passing farm run skipped still running on this machine, or drop the reason.

**Tool calls (5)**
1. Search for the unjudged-cause words across code and docs: my context held only the Go readers, not the prose lists.
2. Search for `gate_host`, local-rerun and free-space wording: other docs and config templates were not in context.
3. `gate-farm.md` lines 605-640 and 836-850, plus a search of tests and docs for the old messages: these parts were unread.
4. The surrounding text of each hit in calls 1 to 3: the searches showed single lines only.
5. The farm route and farm run integration tests: needed to see whether any row asserts a local rerun under a pinned host.

I created no throwaway repository.
