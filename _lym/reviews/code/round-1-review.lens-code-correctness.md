```yaml
lens: code-correctness
outcome: reported
```

Task: code-correctness lens over the diff of `985e88b31..HEAD`, by hand-tracing. I ran no tests.

**Functions and branches traced**

| Changed code | Case run | Result |
|---|---|---|
| `cleanRepo.startTree` | First use succeeds, then second row | Correct: `once` skips, same clean `startTree` returned, and rows only read it |
| `cleanRepo.startTree` | `MkdirTemp` or git fails on first use | Correct outcome: `t.Fatal` exits the closure and `once` counts as done. `read` stays false, so the first row shows the cause and every later row fails with "not read", never passes |
| `cleanRepo.startTree` | `readStartTree` returns false | Correct: fatal in every row |
| `cleanRepo` directory removal | End of the test binary | Correct: `testmain.Main` calls `lymtemp.Remove`. The two `lymtemp.Remove` calls in this package's tests run in helper processes, not the test process |
| `recordingLease.Run`, marker branch | Marker made by the local command | Correct: `runTierCommands` stamps `started` on entry, before any command, so the start precedes the marker, which precedes the farm's end |
| `recordingLease.Run`, marker branch | No local run starts | Correct: `awaitChange` ends after 30 s and returns the same error as before |
| `recordingLease.Run`, marker branch | `ctx` cancelled while waiting | Differs from before: the wait no longer reads `ctx`, but `eventualBound` caps it at 30 s; no wrong result |
| `recordingLease.Run`, marker branch | Empty marker, or second run under the lease | Correct: branch skipped |
| `runFallbackCase`, `besideFarm` piece | Crash row, whose piece is `set -- {args}; case …` | Correct: marker is written first, and the rest of the piece is unchanged |
| `runFallbackCase`, `observe` | First local attempt beside the farm | Correct: returns early as before, with no channel left to close twice |
| `TestGreenRunSubtract_InertCarry` | Rows in order | Correct: three `notes.md` rows share a commit, then `main.go` makes the diff non-inert |
| `TestGreenRunSubtract_InertCarry` | Last row alone by `-run`; `CommitFile` fails | Correct: the row commits its own file; on failure `committed` is unset, so the next row retries |
| python `commitBase` and base choice | `changesHolds`, then the shared base | Correct: the two bases of `test_failing.py` differ, so the second commit is not empty, and every other fixture's base text is in `sharedBase` |
| python row setup | `buildsVenv` after a row that left `.venv` | Correct: `.venv` is removed first |
| python row setup | Earlier rows' uncommitted head files | Correct: the call gets an explicit `changed()` list and `base` |
| typescript base and row setup | Uninstalled rows; empty fixture | Correct: `node_modules` is removed first; the empty fixture lists no test file, so leftovers are not read |
| `scopesHub.reset` | `primeChanged` false on the first step | Correct: prime is already at the seed |
| `scopesHub.reset` | A git call in it fails | Correct: the flag is cleared only after both worktrees are restored |
| `editPrime`, `commitOnPrime` | Write or commit fails midway | Correct: the flag is set before the change |
| Held-tests step | Second call after the first pass | Correct: untracked files make the tree dirty, so no green record carries |
| `--card` step, new cwd loop | Six records, two of them vet | Correct: leaves root, nested, root (tier1), root (guard) |
| dotnet step, `--card` after the edit | `Circle.cs` still edited | Correct: `dotnetScope` derives the card form from the seeds alone, so the edit cannot select the class for it |
| Replaced-module step, `none` call | Prime note still uncommitted | Correct: dirty tree, so nothing carries |
| Two-tier edit step | Dirty-paths read broken alone | Correct: tier0 would be recorded, since HEAD is unchanged, and the step fails |
| Two-tier edit step | HEAD-tree read broken alone | Correct: tier1 would be recorded, since the tree is clean, and the step fails |
| Detached-runner lease step | Earlier abandoned record in the hub | Correct: `Start.After(stepStart)` excludes it |
| `f.requireFree` in the runner steps | Slots held or a wait record left | Correct: same two checks as the removed local helper |
| `BuildWorktree` step | `source.txt` left in the shared prime | Correct: it is the last step, and the earlier env-module step removes its file |

**Findings**

None. No case gave a wrong result, a swallowed error or an inconsistent state on a failure path.

**Tool calls (3)**

1. `dotnetscope.go`, the helper roles and the env-module steps of `test_integration_test.go`: needed to see whether `--card` reads the diff, which process calls `lymtemp.Remove`, and whether env files outlive their step.
2. `endedLease.Run`, `BuildWorktree` and the places that set `SkippedRerun.Start`: callees of the changed code that I had not read.
3. `tierrun.go`, where `started` is stamped: needed to check the marker's ordering claim.

I created no throwaway repository.
