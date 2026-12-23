```yaml
lens: existing-paths
outcome: reported
```

Task: review the decision record through the `existing-paths` lens: which running code writes, resets or reads what each decision introduces.

**Paths traced**

D1, D6 (kind, status, stamp)
- `queue.go` `releases`/`stampReleases`: act on tasks only, and not from `failed`. D3 and D6 decide the change. Survives.
- `releasesProject` and the hub view release (`hubview/boardwrite.go:329,366`): refuse any kind but task. D6 names the button. Survives.
- `handles.go:40` letter owners and the triage, front-task and slot filters on `KindTask`: skip an action. Survives.
- `Store.Prune`, rename, removal and merge rewriting `depends_on`: the stamp survives (D6 exempts them). **Breaks D9** (finding 1).
- `replay.go`, merging another machine's commit: the stamp may not survive (finding 5).

D2 (config module)
- `lym config --set/--unset`, any layer (`configcli.go:563`): guarded. Survives.
- `lym config preset`: writes only the shipped table. Survives.
- The editor path (`configcli.go:149,154`): **breaks** (finding 6).

D3, D5 (start, settle)
- `startReady` with `MaxRuns` 0: D3 says no cap applies. Survives.
- `reexecWhenIdle`, a failed re-exec, and a dobby stopped and started by hand: survive.
- `EndSubject` at a takeover ends the runner. D5 settles that as failed. Survives.
- `runproc` ending of the script's group: **breaks** (finding 3).

D4 (locks, prime)
- `Land` row, Finalize, dependency merge, anchor change and the hibernate probe: wait. Survive.
- Forced lock release: the second HEAD read catches it. Survives.
- Landing pusher's parent reset: **breaks** (finding 2).
- `tools/deploy` tree check: **breaks** (finding 4).

D7 (holds)
- `joinQueue`, `gatherBatch`, `runsDue`, `landPrefix`, the pull request merge and the slot count: named in D7. Survive.
- `landMergedBeam` lands before the queue, but only beams, which `holds` cannot name. Survives.

D9 (prune)
- `Land`, `lym board prune` and cleanup all reach the board's one prune. The 7 days survive.

D10: `EndRecord` on Linux survives. On Windows it **breaks** (finding 3).

D8, D11, D12: no existing path undoes them.

**Findings**

1. **MEDIUM, design.** `_lym/discussion/decision-record.md:237` (D9)
   - **Summary:** D9 refuses "any change of `script`, `depends_on` or `holds`" while an action runs, but the board's own prune makes such changes. An action starts when its last dependency is done. That dependency's own `Land` row may still have to prune, which strips the done slug from the running action's `depends_on`. D6 exempts such rewrites from the stamp rule only. Read literally, D9 makes that prune fail or keep a dangling slug. A rename or removal of a held task meets the same refusal.
   - **Evidence:** `internal/battenshed/land.go:226,277`, `internal/battencli/land.go:161`, `internal/boardengine/board.go:859`; `Store.Prune` in `internal/boardengine/store.go`.
   - **Fix:** add to D9: "Slugs that the board strips or rewrites by itself, at a prune, a removal, a merge or a rename of another entry, are no such change and go through." Add that prune to the D9 acceptance row.

2. **MEDIUM, design.** `_lym/discussion/decision-record.md:106` (D4, step 4)
   - **Summary:** the runner waits for the push while holding the parent lock that the pusher's recovery needs. When origin has moved, the pusher may have to reset the prime's branch. `resetUnderParentLock` tries the lock once and fails while anyone holds it. The runner's wait then cannot succeed: it blocks landings for 10 minutes and the action fails. The record cites this function only as the model for the owner record (line 277).
   - **Evidence:** `internal/runpusher/parentseams.go:105-125,317`; `internal/runpusher/run.go:847` (comment).
   - **Not verified:** which push rejections lead to the reset.
   - **Fix:** in D4, do the clean wait, pull and push wait under the land lock alone. Then take the parent lock and read again that the tree is clean and origin holds HEAD. If not, free the parent lock and repeat within the same limits. Adjust the 40-minute bound.

3. **MEDIUM, design.** `_lym/discussion/decision-record.md:148` (D5; also D4 line 110 and D10 line 243)
   - **Summary:** `internal/runproc` cannot do what these decisions ask of it.
     - It exports no way to end a recorded process group. It ends registered processes, and finds descendants only while the registered ancestor lives. With runner and shell dead, the script's children are out of its reach, and `PATTERN-child-processes` bars another route.
     - On Windows its end functions signal nothing, so `lym action stop` would end nothing there.
     - "The shell ends when the runner dies" holds on Linux only through `RunTied`. On macOS `tie_other.go` does nothing.
   - **Evidence:** `internal/runproc/end.go:67-179`; `internal/verifyrun/tie_linux.go`, `tie_other.go`.
   - **Fix:** D5 names a new `runproc` function that ends a recorded process group, checked against the recorded start time. D4 and D10 state the result per platform: on Windows the runner holds the script in a kill-on-close job and ends itself on reading the stop mark; on macOS the dobby's group end covers the script.

4. **MEDIUM, design.** `_lym/discussion/decision-record.md:278` (Constraints)
   - **Summary:** the record says steps 3 and 4 prevent `tools/deploy`'s refusal of a dirty tree. That is false for untracked files. Step 3 waits for clean tracked files, while `tools/deploy` refuses any `git status --porcelain` output, untracked files included. One stray file in the prime fails the deploy after all landings have waited for it.
   - **Evidence:** the status check in `tools/deploy/main.go`; `PrimeDirty` in `internal/battencli/land.go`.
   - **Fix:** say that step 3 covers tracked files only, that an untracked file still makes `tools/deploy` fail, and that the action then ends as failed with that output.

5. **LOW, design.** `_lym/discussion/decision-record.md:177` (D6)
   - **Summary:** the stamp is cleared at the write, so a merge between machines can bypass it. If an orch changes `script` on one machine while the operator releases the entry on another, each write is right on its own board. The replay may then join them into a stamped release of a script the operator never saw.
   - **Evidence:** `internal/boardengine/replay.go:4-11` ("A change only one side made never conflicts").
   - **Not verified:** whether `internal/entrymerge` merges one entry field by field. If it conflicts per entry, this finding falls.
   - **Fix:** the stamp records the `script` it was given for, and the dobby starts an `operator_release` action only when the two match.

6. **LOW, design.** `_lym/discussion/decision-record.md:66` (D2)
   - **Summary:** the guard D2 reuses covers only `--set` and `--unset`. The editor path runs `refuseHubWrite` alone, which lets the hub's orch through, so only the terminal check stops an agent there. "Every agent session … is refused a write of this module" is not true of that path.
   - **Evidence:** `internal/configcli/configcli.go:149-157,562-565,597-599`; `internal/configcli/hubwide.go:81-107,149`.
   - **Fix:** D2 says that the refusal for the `action` module also runs before the editor opens, in every layer.

**Tool calls** (I created no throwaway repository)
1. Read `decision-record.md`: the summary had dropped its text.
2. Read `support-log.md`: same reason.
3. Read the config write paths and guards: I lacked the editor and preset paths' code.
4. Read the pusher's parent reset and `battencli/land.go`: I lacked when the reset gives up.
5. Searched for dependency readers, handle letters and kind checks: I lacked the readers outside the board engine.
6. Read the head of `replay.go` and listed the process-ending and prune callers: I lacked both caller lists.
