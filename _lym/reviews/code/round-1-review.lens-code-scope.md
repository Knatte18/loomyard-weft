```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens. Trace each change in the diff to the goal point that asks for it.

**Decisions.** The answer key is the decision record alone. Its `## Goal` holds four points, and it has no `Added after Discussion` entries.
- G1: `endSessionByNameVia` takes the hub server lock (`reed-server.lock` in the hub logs directory) across its session check and server teardown.
- G2: `endSessionByNameVia` applies `Down`'s listing rule: an empty listing or an `IsNoServer` error ends the server, and any other failed listing scans the socket, ending the server only when the scan finds nothing.
- G3: `endServerWithoutReedSessionLocked`, which already runs under the boot's server lock, applies the same listing rule.
- G4: the caller of `EndSessionByName` hands it the hub logs directory or the lock path.

**Per change**
- C1, the lock in `endSessionByNameVia`: `acquireServerLockIn` and the defer, from `overlay.go:313` on. `acquireServerLock` now delegates to `acquireServerLockIn` (`serverlock.go:27-42`). Traces to G1.
- C2, the shared listing rule: `noReedSessionLeftLocked` (`serverlock.go:54-84`), called from `endSessionByNameVia` (G2) and from `endServerWithoutReedSessionLocked` at `tmuxconf.go:142-145` (G3). `endSessionAndEmptyServerLocked` now calls it too, so the rule exists in one place; that edit is forced by the extraction, and `Down`'s behaviour is unchanged.
- C3, the new `serverLockDir` parameter on `EndSessionByName` and the throwaway `Engine` that supplies the socket scan (`overlay.go:305-308`): traces to G1, G2 and G4.
- C4, `fabriclayout.HubLogsDir(t.prime.HubPath)` passed in from pair teardown (`pairteardown/reedsession.go:106`): traces to G4.
- C5, the `socketScan` helper (`serverlock.go:44-51`): forced by C2, since both engine call sites need the test seam or the OS scan.
- C6, comments: the `doc.go` server-lock paragraph, the `lock.go` `serverProcesses` field comment, the `serverlock.go` file header and the `acquireServerLock` doc line on lock order. All are forced, because each one described `Down` as the only path that makes the check.
- C7, tests:
  - New test `TestEndSessionByName_EndsTheServerOnlyWhenNoSessionCanRemain`: G1 and G2.
  - Failed-listing rows added to the gone-boot-session table in `tmuxconf_test.go`: G3.
  - Updated `endSessionByNameVia` calls in `endsession_test.go` and `endsession_integration_test.go`: forced by C1 and C3.
  - New `dir` parameter on `serverLockHeld`, and the updated call sites in `lifecycleplan_test.go` and `serverlock_test.go`: forced by the new test, which has no `Engine` to pass.

**Per decision**
- G1: C1, C3, C7.
- G2: C2, C3, C7.
- G3: C2, C7.
- G4: C3, C4.

**Findings:** none. Every change traces to a goal point or is forced by one that does, and every goal point is built. No `Pattern-Departure:` trailer is needed.

Tool calls: none, and I created no throwaway repositories.
