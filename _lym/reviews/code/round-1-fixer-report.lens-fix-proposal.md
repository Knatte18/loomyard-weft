```yaml
lens: fix-proposal
outcome: reported
```

Task: fix-proposal lens on F1 (read the status first, halt in a tent only when the pull request is open). Two findings, both from paths the proposal newly makes reachable inside a tent. No throwaway repositories created.

**1. LOW: a failed status read now replaces the tented halt for an open pull request**
- Changed text: `internal/landingshed/prreview.go`, `closeRecordedPullRequest`, where `pullRequestStatus` runs before `tentedHalt`.
- Case: tented, local or empty-branch "no", record #7 open, `LYM_GITHUB_API_URL` unset.
- The read fails with `ErrNoTentRoute`, returned from the RoundTripper (`internal/githubclient/transport.go:178`), so the HTTP client wraps it in a `*url.Error`.
- `githubclient.IsTransient` answers true for that (`transient.go:43-47`), so the row returns a transient error for the driver to re-step. Before the fix it halted `HaltTented` at once with the host-shell way forward.
- A route that answers 401 or 403 likewise halts with the token way forward instead of the host-shell one.
- This contradicts `HaltTented`'s purpose that no driver re-runs the row in its tent. It needs a misconfigured or failing route, hence LOW. `ErrNoTentRoute`'s message does name its own way forward.

**2. LOW (consequence unverified): the new merged/closed path pushes from inside the tent**
- Changed text: the same function, which now falls through to `removePRRecord` in a tent. The new test row `ATentedNoWithAMergedPullRequestRemovesTheRecordWithNoHalt` asserts `Done` there.
- `CommitRecord` is wired to `pullRequestRecordCommitter` (`internal/loomcli/landingdeps.go:626-670`). It commits, then runs `pairteardown.PushRun` and so `fabricengine.PushPairAnchored`, a synchronous push with no tent check.
- `docs/tenter-network.md:138` says a push from inside a tent is refused.
- The committer swallows only `errPushStopped` and `IsPushOwed` errors. If the tent refusal is classed as neither, the row returns "commit the pull request record" as an error rather than `Done`. A re-step then finds no record and passes.
- I did not read which push failure class a refused tent push gets. The test cannot show it, because its fixture stubs `CommitRecord`.

Tool calls:
1. grep for `CommitRecord`/`Tented` wiring and `git log` of `09a5cf53d`: context lacked how the seams are wired in a tent.
2. grep of `pullRequestRecordCommitter` and tent mentions in `githubclient`: neither had been read.
3. grep of `ErrNoTentRoute` and `shedtransient.Class`: how a tented read failure is classed.
4. rest of the committer and grep of `pairteardown` for tent handling: which push errors it swallows.
5. grep of `tenting.Inside` callers and `githubclient.IsTransient`: whether the push path checks for a tent, and the transient rule.
6. `IsPushOwed` and `PushRun`: what the record push runs.
