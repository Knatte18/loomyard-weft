```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens. I traced the diff's changes to the board entry's goal points (decision record alone; no `Added after Discussion` entries).

**Decisions (goal points of the board entry under `## Goal`)**
- G1: list the strands with one tmux listing of the hub's server, in place of a tmux status per worktree with strands. This covers both callers named: delivery while mail pends (every 1 to 8 s) and the sweep (every 30 to 50 s).
- There are no `Added after Discussion` entries.

**Per change → decision**
1. `internal/reedengine/serverpanes.go`, `ListServerPanes`, `ServerPanes.SessionStrands`, `strandsWindowOf` and `parseServerPanes`, plus the `internal/reedengine/doc.go` lines → G1.
2. `internal/creelcli/delivery.go`: `serverListing`, the `listServer` seam, `listServerOnce` in `Strands`, `worktreeStrands` reading liveness from the listing, `Status` dropped from `worktreeOps`, `wireReed` split out of `wireShuttle`, plus the `internal/creelcli/doc.go` lines → G1.
3. `internal/reedengine/serverpanes_test.go` → forced by change 1 (its tests).
4. `internal/creelcli/delivery_test.go`: stubs moved to the listing seam, the one-listing count, the no-strand-no-listing row, and the removed wire/status skip rows → forced by change 2.
5. `internal/testkit/tmuxrec` (`record.go`, `tmuxrec.go` `Listed`/`ListedStrand`, `scenarios_test.go` `listedStrands`/`checkListingAgrees`, both recordings tests) and the four regenerated `testdata/*.json` recordings → forced by change 1. The replayed `session-not-started` recording must answer the new `list-panes -a` call that creel's integration tests now make; the PATTERN-test-stand-ins contract-test rule needs the real-tmux comparison.
6. Commit fe98523619, a comment rewrap in delivery.go, delivery_test.go, doc.go and serverpanes.go → forced by changes 1 and 2 (the comment lint on their new lines).
7. Commit cee013008, `internal/shuttleengine/claudeengine/sessionname_test.go`, which clears `CLAUDE_CONFIG_DIR` in `writeSessionTranscript` → **none**. It touches a package this task does not change, and it carries no `Pattern-Departure:` trailer.

**Per decision → changes**
- G1 → changes 1 and 2, with forced edits 3 to 6. Both paths are covered: `chaser.probe` and `worker.locate` both reach `hubDelivery.Strands` (internal/creelengine/chase.go:368, internal/creelengine/deliver.go:383), which no longer calls `Status`. `worktreeOps.Status` was removed, so no per-worktree status call is left on the listing path.

**Findings**

- **LOW, scope.** Location: `internal/shuttleengine/claudeengine/sessionname_test.go:14`. The diff changes a test in claudeengine to isolate it from the caller's `CLAUDE_CONFIG_DIR`. The board entry does not ask for this, and no change in the diff forces it. Evidence: diff piece `003-internal-shuttleengine-claudeengine.diff`, lines 9–14; commit cee013008 (subject "fix: keep session-name tests from reading the caller's Claude config directory", no body or trailer) touches only that file. The goal (decision-record.md, `## Goal`) names only the creel strand listing. Fix: move this commit to its own task, or have the parent rule it in scope. If it was needed to clear this run's gate, the change description should say so.

Tool calls:
- `git show --stat` of cee013008 and fe98523619: my context had the subjects but not the files each commit touched, which I needed to tell the forced rewrap from the unrelated test fix.
