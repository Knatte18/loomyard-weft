```yaml
lens: code-affected-set
outcome: reported
```

Task: the code-affected-set lens. For each change in the diff, I traced what else reads or asserts it.

**Per change: the affected set, and whether it is covered**

1. **`RenderRoleFile` returns `(changed bool, err error)`** (`internal/orchengine/prompt.go:111`). Covered.
   - Production callers:
     - `relaunchStrand` (`internal/orchcli/start.go:877`) uses the value.
     - `ResumeContext` (`internal/orchengine/resumecontext.go:32`) discards it, correctly: the compaction hook's pointer always names the role.
     - `Watcher.renderRoleFile` (`internal/orchengine/watcher.go:211`) discards it, correctly. It serves the clear and compaction pointers in `watcher.go` and `watcher_compact.go`, and both always name the role.
   - Test callers: `prompt_test.go:142,151` and `start_test.go:1627` are updated.
   - Its doc comment is updated.
2. **`writeFilled` gains a `written` return and skips the write of an unchanged file** (`prompt.go:231`). Covered.
   - Callers: `RenderRoleFile`, and `renderFile` (`prompt.go:229`), which discards the value.
   - `renderFile`'s callers only see that an unchanged file is no longer rewritten. Its content is the same, so they stay correct.
3. **`launchOrch` and `resumeOrch` gain `roleChanged`** (`start.go:919,952`). Covered.
   - `launchOrch`'s only caller is `relaunchStrand`, and `resumeOrch`'s only caller is `launchOrch`.
   - `relaunchStrand`'s callers (`start.go:697,770,843`, plus `watch.go:230` through `relaunchOrch`) need no change.
4. **The resume now types `RenderRestartPrompt` instead of `RenderReloadPrompt`.** Covered.
   - `RenderReloadPrompt` keeps live callers: `watcher.go:1261` and `resumecontext.go:38`. It is not dead.
   - Its doc comment (`prompt.go:173`) and its stencil's header (`orch-template-reload.md:1`) already describe it as the compaction pointer only, and both stay accurate.
   - Tests that use the reload pointer are about the compaction or idle pointer, not the start's resume, and stay correct:
     - `cli_test.go:830-876` (`TestResumeContext_PrintsHookJSONPerPhaseAndFailsWithoutMark`, idle reload, breaks `orch-template-reload`)
     - `resumecontext_test.go:73-187`
     - `watcher_test.go:1592`
5. **`SkipSkillLoadTurn` set on the orch resume spec** (`start.go:958`). Covered.
   - Readers: `claudeengine.go:270` keeps the pointer on the launch line; `codexengine.go:271` is not reached, since the orch runs on Claude only.
   - The field's doc (`spec.go:176-180`) already says "A resume sets it", which matches.
   - The `orchSpec` doc (`start.go:219`) is updated to "of a fresh launch".
   - The `SessionHeldError` retry reuses the same spec (`start.go:967-968`), so the flag carries to it.
6. **New stencil `orch-template-restart`.** Covered.
   - The embed and registry entry are in `contracts/stencils/stencils.go`; the name constant is in `prompt.go:88`.
   - The one-line and multi-line-override pointer tests (`prompt_test.go`) have rows for it.
   - No hand-kept list of stencils exists elsewhere: grep finds stencil names only in `stencils.go` and `prompt.go`, plus research reports, which are snapshots.
   - PATTERN-stencil-ownership: it is read at call time through `stencilstore.Read`, and orch stencils are exempt from the parent and edit directives. Satisfied.
   - PATTERN-engine-parity: the scan skips `internal/orchcli` and `internal/orchengine`. Not affected.
7. **Docs that describe the start prompt order and continuing after a reboot** (`internal/orchengine/doc.go:33-35,40,268`). Covered and updated.
   - `internal/orchcli/doc.go` names no skill load or reload pointer on resume.
   - `docs/overview.md` and `docs/skills.md` hold no orch resume or pointer wording that the diff makes stale.
8. **Commit message and departures.** Covered.
   - The range is one commit, `7fae117ee`, with no `Pattern-Departure:`, `Loosened-Check:` or `Root-Cause:` trailer.
   - None is needed: the change is an enhancement, not a bug fix, and no assertion was loosened. The existing resume assertions only went from the reload pointer to the restart pointer and gained conditions.
   - The commit message's claims match the diff.
9. **Declared PATTERN changes.** None are declared, so nothing applies.
10. **Stencil wording.** Covered. The diff changes no existing stencil; `orch-template-reload.md` is unchanged, so no rule is dropped or weakened.

**Findings**

- **LOW, consistency — the restart stencil's header misdescribes when `role_changed` is set.**
  - Location: `contracts/stencils/orch/orch-template-restart.md:5`.
  - The header says the marker is set "only when the role's render changed a file since the session read it".
  - `RenderRoleFile` and `writeFilled` (`internal/orchengine/prompt.go:111-128,231-249`) report only whether this render wrote a file, measured against the file on disk.
  - A render by the watcher or `ResumeContext` (`watcher.go:211`, `resumecontext.go:32`) can update the file without the session ever reading it. A later start then finds the file current and leaves the marker unset.
  - The same wording ("changed a role file since the session read it" or "said the session read it") is in the `RenderRestartPrompt` doc comment (`prompt.go:180-182`) and the `restartRoleChangedMarker` comment (`prompt.go:177`).
  - The header should say what the code does: set when the start's own render rewrote a role file.

No other member of the affected set is left wrong.

**Tool calls**
1. Grep across code, contracts and docs for "reload pointer", "every launch path" and `orch-template-reload`, to find docs or tests still describing the reload pointer on resume. The context had no repo-wide search for these phrases outside Go callers.
2. Read `cli_test.go:820-880`, and grepped docs and doc.go for orch resume, skill and pointer wording, to check whether the stencil-break test and the docs depend on the resume path.
3. Grepped `internal/orchcli/doc.go` and `docs/*.md` for skill and relaunch or resume wording, a doc set the context lacked.
4. Grepped `docs/skills.md` and `docs/overview.md` for orch pointer and resume wording, to confirm nothing there is stale.

I created no throwaway repository.
