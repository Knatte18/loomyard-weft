```yaml
lens: code-tests
outcome: reported
```

Task: own the code-tests lens for the diff over `0db4cff..HEAD`, which loads the orch's skills after a compaction.

**Critical behaviours and the tests that pin them**

1. A compact cycle the watcher runs (`lym orch distill`) now runs the skills step: pinned by `TestCompact_CycleReloadsPluginsSkillsThenPointerNamingTheNote` (`internal/orchengine/watcher_compact_test.go:511`). It calls `withSkills()`, and `assertReload` now requires `reloadSkillsCall`, so the test fails if the skills step is skipped.
2. A reload after an auto-compaction, or after a `/compact` typed by hand (same detection path), now runs the skills step: pinned by `TestWatcher_AutoCompactionReloadsPluginsSkillsThenPointer` (`watcher_test.go:1686`). It checks that the calls are plugins, then skills, then the pointer, and that the boundary does not reload twice.
3. A clear cycle (`lym orch refresh`) still runs the skills step: pinned by `TestWatcher_ClearCycleReloadsSkillsThenPointer` (`watcher_test.go:1291`, through `assertReload`).
4. After a compaction, a pointer the session-start hook delivered is skipped once the skills step has run: **no test.** Every test that writes a resume mark (`TestWatcher_HookDeliveredPointerIsSkippedAndAnythingElseIsTyped`, `TestCompact_HookDeliveredPointerIsSkippedAndAStaleMarkIsTyped`, `TestWatcher_ClearCycleTypesThePointerWhenTheMarkPredatesTheBaseline`) now runs with an empty skill list, so `reloadStep` leaves out the skills step.
5. A state saved by an older binary with `reload_skips_skills` set: no test. Unmarshalling ignores the unknown key, and resuming at the skills step is harmless, so this protects nothing critical and is no finding.

The diff adds no narrow tests; it only renames and extends existing broad ones. The asserts it drops on `ReloadSkipsSkills` go with the deleted field, so they do not loosen any check.

**Finding**

- **Severity:** MEDIUM
- **Class:** design
- **Location:** `internal/orchengine/watcher_test.go:1615` and `internal/orchengine/watcher_compact_test.go:570`, where the diff removed `e.withSkills()`.
- **Summary:** The diff removed `withSkills()` from both compaction tests of the hook-delivered pointer, so no test drives the path production now takes. In that path the hook delivers the pointer, the skills turn runs after it, and only then does the pointer step check the mark.
  - If that check broke, the pointer would be typed twice or resuming would stall until `resume timed out`, with the creel hold still taken.
  - Before the diff these tests ran with the production-like skill list; now they run with an empty one, which a real orch never has.
- **Evidence:**
  - `watcher.go`: `reloadStep` drops the skills step only when the skill list is empty; `typeReloadStep` checks `hookDelivered` only at the pointer step, which follows `settleSkillTurn`.
  - The grep of `WriteResumeMark` callers finds no test that also calls `withSkills()`.
- **Fix:** In both tests, restore `e.withSkills()` and add `e.endTurn("skills loaded")` after the plugins tick. Make each test's `wantCalls` / pointer count include `reloadSkillsCall`, so it checks that the skills load is still typed and the delivered pointer is not.

**Tool calls**

1. Read `watcher_compact_test.go:508-520`, `newCompactEnv` and every `withSkills()` call, to see whether the compact-cycle test and its env set skills.
2. Read `watcher_test.go:1555-1584`, to check whether the test that calls `withSkills()` at line 1568 is a hook-delivered test (it is not).
3. Grepped the `WriteResumeMark` call sites and read `watcher_test.go:1686-1700`, to confirm that no resume-mark test runs with skills.

I created no throwaway repositories.
