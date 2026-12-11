```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens. Trace each change in the diff to a goal point of the board entry, and each goal point to the changes that build it.

**Decisions.** The record has no `Added after Discussion` entries, so the decisions are the goal points of the board entry:
- G1: probe through tenter, with the session's own config, at the check start before each LLM session launch.
- G2: the account's Claude plugin tree.
- G3: Bolt's `_lym/config/` and `.lym/config/`.
- G4: the account's `settings.json` and `.credentials.json`.
- G5: lym's install directory.
- G6: the prebuilt `lym` binaries under Bolt's `.lym/gate/`.
- G7: `.git/config`, `config.worktree` and `hooks/` of the code repository, the records store and Bolt.
- G8: a writable path refuses the launch with an error that names the path and the policy file, the same way as a tenter refusal.
- G9: only while `shuttle.tenting` is on.

**Changes, each with the decision it traces to:**
- C1. `internal/tenting/tenting.go` (`probeScript`, `Check` taking guarded paths, `Check.Writable`, `writableOf`, `GrantsFile`) and `probe_test.go`: G1 and G8.
- C2. `internal/dotgit` `ProgramPaths` and its constants, with the package and file docs: G7.
- C3. `internal/shuttleengine/tenter.go` (`checkSessionStart`, `guardedPaths`, `tenterSeams.lymBinary`, the new `checkTenterStart` signature) and the `tenter_test.go` rows: G1, G3, G5, G6, G7, G8 and G9. G9 holds because the check runs only inside `launchWithTenter`, after the switch is read.
- C4. `Launch.GuardedPaths` (`engine.go`), Claude's `accountGuardedPaths` in `Prepare` and `OpenLaunch`, and the `settings_test.go` assertion: G2 and G4.
- C5. `UserSetup.PluginTree`, set in `claudeengine/usersetup.go` and used by Codex `Prepare` as its guarded path, with the `usersetup_test.go` assertions in both engines: G2, for the engine whose plugin hooks lym runs.
- C6. `tentingrestart.go`, where `TentingChanged` and `tenterAcceptsRestart` now call `checkSessionStart(…, Launch{})`: G1, on the restart path.
- C7. `accountregistry.go`'s `sharedAccountEntries` now built from named constants: forced by C4. C4 introduces `accountSettingsFileName`, and `PATTERN-code-conventions` asks for one named constant per path name, so the literal list could not stay.
- C8. `startup_test.go` and `tenter_test.go` move from `==` to `reflect.DeepEqual`: forced by C4, since the slice field makes `Launch` non-comparable.
- C9. `accountrelaunch_test.go` and `fixture_test.go` seam signatures, and `fixtureLymBinary`: forced by C1 and C3.
- C10. `shuttleengine/doc.go`, the `tenting` package doc and the method doc comments: forced by C1 and C3.
- C11. The outcome lines in the preamble of `docs/research/llm-code-run-unconfined.md` and in `docs/research/README.md`: forced by `PATTERN-research-preamble`, since the change acts on the study.

No change is unrequested scope.

**Decisions, each with the changes that build it:**
- G1: C1, C3, C6.
- G2: C4, C5.
- G3: C3.
- G4: C4.
- G5: C3.
- G6: C3.
- G7: C2 and C3, partly; the records store's own `config.worktree` is not built (finding 1).
- G8: C1 and C3. The writable-path error does not wrap `tenting.ErrRefused`, but no production caller outside `internal/tenting` branches on `ErrRefused`, so the launch reports and fails the same way. Not a finding.
- G9: C3.

**Findings**

1. MEDIUM, class `scope`, location `internal/shuttleengine/tenter.go` (`guardedPaths`). G7 asks for the `config.worktree` of the records store, and the diff never probes it.
   - `guardedPaths` probes `ProgramPaths` of the worktree root and of Bolt only (diff 003, tenter.go +131..+146). Bolt's git dir is `loomyard-weft/.git/worktrees/_bolt`, so its `config.worktree` is the Bolt worktree's alone.
   - The task's records worktree has its own git dir and its own `config.worktree`, which nothing probes. Bolt's common dir covers only the records store's shared `config` and `hooks`.
   - `_lym/landing/summary.md` "Design decisions" item 4 states the omission ("The records store's own `config.worktree` is not probed").
   - The record holds no ruling and no `Added after Discussion` entry that accepts the gap.
   - The summary's reason (git reads that file only once the shared config turns it on) applies equally to the code repository's `config.worktree`, which the diff does probe. So the reason does not license dropping the goal's item.
   - Fix: probe the records worktree's `config.worktree`, or have the parent rule the gap accepted.
   - Evidence: the board entry's Goal, "the `.git/config`, `config.worktree` and `hooks/` of the code repository, the records store and Bolt"; diff 003 lines 288-302; `summary.md` lines 1048-1049.

No throwaway repository was created.

Tool calls:
1. grep for `ErrRefused` across `internal` and `cmd`, outside `internal/tenting`. My context did not show whether any caller branches on that error, and that settles whether G8's "the same way" holds.
