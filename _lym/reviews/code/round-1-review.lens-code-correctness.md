```yaml
lens: code-correctness
outcome: reported
```

Task restated: check the code-correctness lens over `git diff 0901d98a..HEAD` ("An action holds named tasks before they land"), running each added or changed function, branch and error path on concrete inputs. Everything below comes from reading the code; I ran no test.

## Lens list

**`internal/landingshed`**

| Function or branch | Case run | Result |
|---|---|---|
| `HoldDeps.read`, `stands`, `holder` | nil seam; error; 0, 1 and 3 actions | correct |
| `holdWait.show` | same holder twice; holder change; unread after A1; failed record write | correct |
| `holdWait.showStatus` | failed write during the wait, retried by the next poll | correct |
| `holdWait.end` | the restoring status write fails | **not correct, F4** |
| `waitForHold` | no hold; pause; cancelled sleep; failed sleep; work already on the parent | correct |
| `waitForHold` → `keepOutOfBatches` | nil queue; no entry; read and write failures | correct |
| `waitForHold` → `keepOutOfBatches` | a resumed run whose entry has no outcome | **not correct, F3** |
| `nothingLeftToLand` | landed; held; both read failures | correct |
| `stopForHold` | no hold; nil queue; failed `Remove`; no lock store | correct |
| `Call`, hold check before the merge and at step 5a | `held` true; `syncParent` just brought the work in; pull request already merged | correct |
| `landPrefix`, `leadBatch`, `bisectBatch` | a hold found under the lock, then `lockFreed` | correct, no rebuild after the lock is lost |
| batch member `stands` | held; not held | correct |
| batch member `stands` | failed read | outcome correct, error dropped, **F6** |

**`internal/loomcli`, `internal/battencli`, `internal/dobbyengine`**

| Function or branch | Case run | Result |
|---|---|---|
| `landingHoldDeps.Actions` | no handle; decode error; wrong version | correct |
| `landingHoldDeps.Actions` | `board.json` missing | **not correct, F2** |
| `ShowStatus` | board does not open; empty detail | correct |
| `landingHeld` | `landing · Finalize · A1`; nil status | correct |
| `DeclaredWait` | record absent; dead owner; read error; `Hold` set | correct |
| `readRunningStalls` | hold standing | correct |
| `readRunningStalls` | hold just ended | **not correct, F1** |
| `parentLockWaiting` | `Hold` set and empty | correct |

**`internal/boardengine`, `internal/actionconfig`**

| Function or branch | Case run | Result |
|---|---|---|
| `HoldingActions`, `holdsLanding` | nil status; draft; parked; failed; running; done | correct |
| `checkCycle`, `addWaits` | cycle found from either end; done action; held entry not open | correct |
| `checkAddedHolds` | new action; changed script; emptied holds; nil scripts; note, done, front and absent slugs | correct |
| `stripReferences`, prune, remove, rename, `scopeChanged` | nil and empty holds | correct |
| `checkActionLocks` | `ownWait` nil and set | correct |
| `actionsSection` | `handlesOf` indexed by position | correct, it returns one name per slug |
| `refusedDependency` | refused slug found in `holds` | right refusal, wrong text, **F5** |
| `actionconfig` unknown-key message | verbs against arguments | correct |

## Findings

**F1 · MEDIUM · design · `internal/dobbyengine/runstall.go:190`**
- **Summary:** held time counts toward the overrun bound once the hold ends.
- **Case:** a run is held in Finalize for ten hours, then the action is done. `declaredWait` turns false, but row and history length are unchanged, so `sight.Since` still names the start of the row. The first tick that does not see the run at work opens an overrun stall at once.
- **Evidence:** `runstall.go:150-155` (`Since` resets only on a new row or history length), `:179-181` (the wait only skips the check), `:190` and `:201` (`stood` subtracts only sleeps and pauses); `internal/battencli/dobbynotice.go:247-249`.

**F2 · MEDIUM · design · `internal/loomcli/landinghold.go:24`**
- **Summary:** a missing `board.json` reads as "nothing holds", so the run lands. D7 says an unreadable board never lets a run through.
- **Case:** the file is absent. `Load` returns nil with no tasks, `Actions` returns no handles, and both the wait and the re-read under the lock pass.
- **Evidence:** `internal/boardengine/store.go:170` and `:193`; `internal/boardengine/parentbeam.go:85-91`; `internal/landingshed/finalize_hold.go:43-45`.

**F3 · LOW · design · `internal/landingshed/finalize_hold.go:130`**
- **Summary:** a run that was only held keeps a `failed` queue outcome after the hold ends, so it lands alone and never in a batch.
- **Case:** a resumed run still has an entry with no outcome. The wait sets it to `failed`, nothing on the wait's exit clears it, and the next `Join` keeps it.
- **Evidence:** `finalize_queue.go:322-329` and `:146-147` (`failed` gives `queueAlone`); `internal/landingqueue/queue.go:160-170` (`Join` keeps a failed outcome).

**F4 · LOW · design · `internal/landingshed/finalize_hold.go:107`**
- **Summary:** if the one status write that ends the wait fails, the board keeps showing the run as held by A1. `landingHeld` reads that status, so the run also keeps counting as taking no run place.
- **Case:** `ShowStatus("")` fails and is only logged. The driver's own seam already has `landing · Finalize` as its last status, so it skips the same write until the status changes.
- **Evidence:** `finalize_hold.go:97-100` and `:106-107`; `internal/loomcli/wiring.go:292-296`.

**F5 · LOW · design · `internal/boardengine/replay.go:749` and `:863`**
- **Summary:** misreported error. An action refused over a slug in its `holds` is told it "depends on" that slug.
- **Evidence:** `replay.go:713-714` (covers `depends_on` or `holds`), with the text at `:749` and `:863`.

**F6 · LOW · design · `internal/landingshed/finalize_batch.go:71`**
- **Summary:** swallowed error. A failed board read leaves the member out of the batch with no log line, while the pause and task-head reads beside it log a warning.
- **Evidence:** `finalize_batch.go:71`; `finalize_hold.go:43-45`.

**Not settled:** whether the deferred `holdWait.end` can write `landing · Finalize` back after a cancel has cleared the board status. My search of `internal/battencli/cancel*.go` matched nothing, so I do not report it as a finding.

## Tool calls (4 of 6)

1. `landingqueue/queue.go`, `Store.Load`, `mergeOnGitHub`: the manifest lacked what `Join` keeps, how a missing board loads, and the merge just after the hold check.
2. `parentHoldsWork`, `landingForDecision`, `handlesOf`, plus two searches (`MemberDeps` wiring, bolt file writes) that fed no finding: these callees were one hop beyond the manifest.
3. `finalize_hold.go`, `keepOutOfBatches`, `landinghold.go`, `ReadTasks`: `ReadTasks` was not in context. The rest was a re-read, because a context summary had dropped the line numbers.
4. Hold call sites, `refusedDependency`, `readRunningStalls`, `DeclaredWait`, `newCommitStatusSeam`, and a search of the cancel files: again for line numbers the summary had dropped, and the cancel order was never read.
