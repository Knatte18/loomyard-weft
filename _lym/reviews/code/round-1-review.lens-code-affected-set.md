```yaml
lens: code-affected-set
outcome: reported
```

Lens code-affected-set: I checked what the diff forces outside the lines it touches.

**Per change, the set found and whether it is covered:**

1. **New `brokerLoadedCap` (30 s) and `loadedCapFor`, which writes `claude.keep_warm_cap_roles.&lt;role&gt;`.**
   - Readers: `claudeengine.keepWarmCapFor` and `ValidateKeepWarm` (command.go:257-313), reached through `shuttleengines.KeepWarm` (keepwarm.go). That resolver feeds `creelcli.GitBroker` (brokerdial.go:44), which sets the broker connection deadline, and `shuttleengines.access` joinCap (access.go:76), which bounds the gated run's join.
   - The role comes from `LYM_STRAND_NAME`. The pane exports it (reedengine/panebin.go:48), and `startTented`'s `env` prefix keeps it. Covered.
   - The 30 s cap passes validation: the stamped floor is 5 s, and 30 s is below the prompt-cache lifetime. Covered.
   - Dotted keys are supported by `configengine.Set` and `yamlengine` (set.go:903, layers.go:378). Covered.
   - The config is written to the same layer as the existing `keep_warm_cap`, and before `addPair`. Covered.
2. **`brokerCallWindow`: from 45 s to 120 s.** Its one reader is `tentedCall.wait` (smoke_broker_test.go:399-404), which all three broker tests use through `tented`. No doc names the constant. The code is covered; the commit trailer is not (finding 2).
3. **Comment on `brokerKeepWarmCap` (smoke_broker_test.go:51).** It still says the cap belongs to "every tented call". Not covered (finding 1).
4. **`brokerWriterRole` replaces the literal `"darn"`.** Every use site is changed (gitshim:39,46; hostruns:217,228). Covered.
5. **Repository rules:**
   - PATTERN-test-speed ("No test compares a measured real time to a bound…", pattern/PATTERN-test-speed.md:247): the cap is a production limit set through config, not a time comparison. Covered.
   - Declared PATTERN changes: none declared. Nothing to land.
   - Docs and stencils: none name the changed constants (repo-wide grep). Covered.
6. **Commit trailers (2a354a808):**
   - `Root-Cause` names the shared 5 s cap that bounds the broker answer and the join, and the diff changes exactly that. Covered.
   - The first two `Loosened-Check` trailers match the diff. 201 ms matches internal/gitshim/doc.go:24, and 45→120 is the arithmetic from 3·5+30 to 3·30+30. Covered.
   - The third `Loosened-Check` trailer: finding 2.

**Findings:**

- **F1 — MEDIUM, consistency.** internal/creelcli/smoke_broker_test.go:51. The `brokerKeepWarmCap` comment says "the keep-warm cap of every tented call". After the diff, the roles `darn` and `webster` take `brokerLoadedCap` in the git-shim and merge tests, so the comment is false. Evidence: smoke_broker_test.go:51-57 and smoke_broker_hostruns_test.go:169-178, 217.
- **F2 — MEDIUM, consistency.** Commit 2a354a808, the `Loosened-Check` trailer for the call window. It names only `TestSmokeTentedCallerReachesReedOnlyThroughTheBroker`, whose caller keeps the 5 s cap and so gains nothing from a window sized for 30 s calls. The window `brokerCallWindow` is shared through `tentedCall.wait` (smoke_broker_test.go:399-404), so it also widens from 45 s to 120 s in `TestSmokeTentedGitReachesTheHostThroughTheShim` and `TestSmokeTentedMergeTaskRunsItsStepsOnTheHost`, the tests that need it, and no trailer names those. Its cause ("no call reached the old window") is not a measurement. The derivation is reachable from the branch: two chained 30 s answers plus the tent's start exceed 45 s. A new commit's trailer could name those two tests with that derivation, or the 5 s-cap caller could keep a window derived from `brokerKeepWarmCap`.

Tool calls:
1. A grep for docs naming `brokerKeepWarmCap`, `brokerCallWindow` or a 45 s window, plus PATTERN-test-speed's timing rules. My context lacked the doc set beyond the creelcli files and the pattern background text.

I created no throwaway repositories.
