```yaml
lens: code-affected-set
outcome: reported
```

**Per change — the set found, covered or not**

1. `ResolveWorktreeAccount` → `CheckWorktreeAccount`, `PickAccount` → `CheckAccount`: set = adoptcli/deps.go, battencli/wire.go, battencli/accountpick_integration_test.go, accountkeeper_test.go, pickorder_test.go, claudeengine/doc.go. Covered (grep finds no leftover `PickAccount(`, `ResolveWorktreeAccount`, `rowKeep`, `keepEntry` in production; `TestPickAccount` in accountpick_test.go is the unrelated pure `pickAccount` helper).
2. `CarryTranscript`/`CheckResume` gain `runDir`: set = engine.go, run.go:1196,1202, fakes (fakes_test.go, gate_test.go, accountrelaunch_test.go, shuttlefake.go), resume_test.go, accountswitch_test.go. Covered.
3. New `Spec.ResumeRunDir`: set = every site setting `ResumeSessionID`: relaunch.go:48, accountrelaunch.go:338, crashresume.go:74, loomshed/samplersession.go:217, landingshed/prsession.go:77, orchcli/start.go:857. **Not covered** for the sampler and PR-Review resumes (finding 1); orch resume is account-orch's export, out of this part.
4. Worktree creation no longer picks / auto picks per fresh session: set = docs/overview.md (changed), help/doc text describing "the account a new auto worktree takes", and the `lym claude account show` output string. **Not covered** (finding 2).
5. `AccountKeeper` interface `CheckAccount`/`ReserveAccount`: set = only implementer claudeengine/accountkeeper.go; callers battencli/accountpick.go, pairteardown (DropAccount only). Covered, except interface doc on `Next`/resolve (part of finding 2).
6. `Deps.AdmitStart`, `StartState.AccountWait`, `WaitingTask.AccountWait`: set = beamcli/dobbydeps.go, overviewdobby.go + test, view.go, updateStart delete condition, dobbyengine/doc.go. Covered.
7. Session ledger reservation gains `hub`/`worktree`/`taken`: readers forecast.go (reserved count), recordLaunch (delete by launch id), pruneRecords. Covered.
8. beam template `account` comment: updated; no `default`/threshold remains. Covered.
9. PATTERN declared changes: none declared → nothing to land. Commit trailers: no `Pattern-Departure`, `Loosened-Check` or `Root-Cause` trailers in the range; nothing to judge.

**Findings**

1. BLOCKING — design — `internal/landingshed/prsession.go:77` and `internal/loomshed/samplersession.go:217` — The PR-Review and sampler session resumes set `ResumeSessionID` but no `ResumeRunDir`, so under `auto` the resume no longer stays on the account the session ran under: `resumeConfigDir("")` falls to `launchConfigDir()`, which now picks anew (empty session), the carry/check go there, and `Prepare` then picks anew again via `resolveLaunchAccount`→`settleRow` with the session's own kind/model, possibly landing on another account where the transcript is absent, so the resume fails. Before this diff an `auto` row kept its account so these resumes were stable; D9 says "A resume stays on the account its run directory records". Evidence: prsession.go:77, samplersession.go:217 (no ResumeRunDir); resume.go `resumeConfigDir` (empty runDir path); accountrow.go `resolveSetting` (auto picks anew); run.go:646,727 (start path).

2. MEDIUM — consistency — `internal/shuttleengine/claudeengine/accountverbs.go:95,151,263` (and its output asserted in accountverbs_test.go:353,394,420) — The "new auto worktree" wording is left stale across the repository: the account view still prints "a new auto worktree gets …" while worktree creation no longer picks and `auto` picks per fresh session. Also stale: claudeengine/doc.go:156,170; shuttleengine/accountkeeper.go:42,180; claudecli/cli.go:194 (help); battencli/overview.go:692 (help), battencli/overviewaccounts.go:27; boardengine/beammodes.go:91,259,340; hubgeom/beammodes.go:323; beamcli/doc.go:220. The diff changed docs/overview.md to "a fresh auto session would take now" but left the rest. Evidence: grep results at those lines.

Tool calls:
1. grep for leftovers of renamed symbols and resume callers — manifest held no repo-wide caller search.
2. grep for `ResumeSessionID` setters / AccountKeeper implementers / stale "new auto worktree" wording — affected callers and text outside the diff.
3. sed of samplersession.go, prsession.go, orchcli/start.go and launchConfigDir doc — read the resume builders found by grep.
4. grep of run.go for checkResume/Prepare order and the shed packages for ResumeRunDir — confirm the start path those builders go through.

No throwaway repositories created.
