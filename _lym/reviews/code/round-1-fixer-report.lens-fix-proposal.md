```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the reviewer's proposals that the fix applied as written (lens fix-proposal).

**Findings**

1. **MEDIUM** — `docs/overview.md`, F6's added sentence "A caller whose reed work no broker request covers builds the in-process engine through `shuttleengines.InProcessReed`".
   - **Problem:** it restates, unqualified, the claim F3 found false and narrowed in `PATTERN-strand-broker.md`. The overview and the PATTERN now disagree, and the overview disagrees with the code.
   - **Evidence:** the PATTERN now limits the rule to a caller "that does not check the tent mark itself". It also says a caller that switches on the mark builds the engine itself. `orchcli.wireCLI` and loom's `wire` call `reedengine.New`, although some of their verbs have no broker request (`orch watch`, `rc-on`, `move-account`, `loom run`).

2. **LOW** — `internal/pairteardown/doc.go`, the "Pull request" section, which F4's edit changed.
   - **Problem:** "Inside a tent an open pull request stays open, and a Warn names the operator's close from a host shell" now describes a path no teardown reaches. The next sentence, F4's new one, says the session end and the cancel refuse inside a tent before they end anything.
   - **Evidence:** `closePR` is called only from `EndForCancel`, which now refuses first, and from `RemovePair`, which "runs only after the session end succeeded for the same request". The `tenting.Inside()` argument in `pullrequest.go:78` is likewise never true on those routes.

**Note for the fixer-report, not a finding:** F4's premise that the gone-worktree path "still fails on the refused socket grant" looks false in the code. `TmuxCmd.hasSession` (`internal/reedengine/overlay.go`) maps any tmux exit 1 to "absent", so `EndSessionByName` would return `(false, nil)` and leave the session unkilled without an error. This assumes a refused connect exits 1, which I did not run. The new refusal is still the better behaviour, but the report should not say that path used to fail.

No other breakage found in the F1, F2, F3, F5, F7 or F8 changes. The new tent checks in `pairteardown` do not make its fake-driven tests depend on the environment, because `TestMain` has no build tag and `tmuxkit.Main` unsets `LYM_TENTED`.

No throwaway repositories created.

Tool calls:
- Read the head of `testmain_integration_test.go`, part of `tmuxkit.go`, `EndSessionByName` and `tentedRefusedVerbs`; my context held none of these bodies.
- Read `hasSession`, `IsNoServer` and `acquireServerLockIn`; my context lacked how the session probe treats errors.
