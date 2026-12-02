```yaml
lens: code-tests
outcome: reported
```

Lens: code-tests. For each behaviour the diff adds or changes, I named the test that would fail if it broke.

**Behaviour → pinning test**
- **F1, shared manifest keys in both engines** → `TestPrepare_WritesTheManifest` in `claudeengine` and the matching test in `codexengine`. Both assert literal keys, so a changed key value fails them. The parity tests catch a key that differs between engines.
- **F4, `MissingItemWayForward` used in the verb and the tests** → this is static prose, so it is exempt. No test is needed.
- **F7, `manifestEngines` builds the set under the no-run seams** → `TestManifestEngines_CodexPrepareRunsNoHookOrProbe`. Its hook half pins the wiring. Its probe half does not (finding 1).
- **F7, `TestMain` stand-in for `codexengine.LymBinary`** → this is support code, and the F7 test exercises it.
- **F8, keys for a sub-folder anchor** → the `SubFolderAnchorKeysEachInstructionFileFromTheRepositoryRoot` row. If keys were anchor-relative, the row would get `../CLAUDE.md` and `CLAUDE.md` and fail.
- **F9, a failed file-entry read keeps the passages** → `TestStandingFromHeddle_AFailedFileEntryReadKeepsThePassages`. No test covers how `readHeddleStanding` passes the error on and returns a nil error. The change description says a real store cannot provoke that case, so it is not a finding.
- **F13, every compared channel reaches a Claude manifest** → the `comparedChannels` loop in `TestSeats_CodexManifestHoldsClaudes`, which checks against a list written as literals. This is pinned.
- **F5, the `refuse_raw` row reaches the Claude manifests** → the `refuseRawRowNames` loop in the same test. It passes without checking anything when the derived list is empty (finding 2).
- **F14, the burler assistant seats and the fanned seats that fork** → the `built` and `fannedForks` checks in `TestSeats_CodexManifestHoldsClaudes`. These are pinned.
- **F15, a failed strand registration keeps no manifest copy** → the `AFailedStrandRegistrationLeavesNoCopy` row in `TestRunner_Start_KeepsTheManifestCopy`. If `copyManifest` moved above `AddStrand`, a `manifests` entry would remain and the row would fail.
- **`fannedBurlerPrefix` refactor** → `TestSeats_CodexManifestHoldsClaudes`.
- **Commit 7e5387c2a, the fixture's Claude directory moved to `base/.claude`** → the new channel checks would fail without it. Under the old `claude-config` path, a default-account launch unsets `CLAUDE_CONFIG_DIR` (`accountenv.go:111-118`), so Claude's manifest would hold no plugin-context or skill items. This is pinned.

**Findings**

1. **LOW, design.** `internal/shuttlecli/manifest_test.go:59-62` (`TestManifestEngines_CodexPrepareRunsNoHookOrProbe`)
   - **Problem:** The test does not prove the sandbox probe stayed unrun, though its doc says "so neither the hook nor the probe ran".
   - **Why:** The real probe (`internal/shuttleengine/codexengine/sandbox.go:38-57`) returns nil when `codex sandbox` starts. `auto` then settles to `workspace-write`, the same value `ConfiguredSandbox` gives.
   - **Effect:** Suppose a wiring sets `RunHook` but leaves `SandboxProbe` nil, so the real probe runs. On a machine where Codex's sandbox starts, that passes the test, and the tier0 test spawns `codex`.
   - **Fix:** Make the probe's absence observable, for example by checking that a fixture-planted Codex binary was never called. Otherwise narrow the doc comment to the hook.

2. **LOW, design.** `internal/shuttleparity/seats_test.go:109-122` (`refuseRawRowNames`) and its loop at `:334-338`
   - **Problem:** The expected guard names come from `shellguard.Rows`, the same table the engines build their guard rows from.
   - **Why:** `shellguard/rows.go:779-780` says a non-empty list "adds the refuse-raw row … an empty one adds none". If that ever adds nothing, `refuseRawRowNames()` returns an empty list.
   - **Effect:** The loop would then check nothing, against the doc comment's "It fails when no Claude manifest holds … the refuse row" (`:240`).
   - **Fix:** Fail when `refuseRawRowNames()` is empty, so the derived set cannot silently be empty.

Tool calls (2):
- `grep` of `shellguard/rows.go` and `codexengine/usersetup.go`, plus `sed` of the `claudeengine` manifest fixture: I needed the refuse-row contract, Codex's handling of unrun hooks, and whether the fixture's anchor holds the root `CLAUDE.md`.
- `sed` of `codexengine/sandbox.go` and `usersetup.go`: I needed what the real sandbox probe returns, to judge the F7 test's probe claim.

No throwaway repositories were created.
