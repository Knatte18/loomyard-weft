```yaml
lens: code-scope
outcome: reported
```

Lens: code-scope — trace of the diff's changes to the goal points under `## Goal` and the record's `Added after Discussion` entries.

**Per change → goal point**
- C1 `CheckWorktreeAccount` replacing `ResolveWorktreeAccount`, `AccountKeeper.CheckAccount`, claudeengine `CheckAccount`, `rowKeep` removal, adoptcli/batten wire and test updates → G12 (worktree creation checks, picks nothing).
- C2 `battencli.AdmitTaskStart` + beamcli `AdmitStart` wiring → G2 (dobby asks before a run), G5 (no capability ⇒ always admitted).
- C3 dobbyengine `Deps.AdmitStart`, `admitStart`, `StartState.AccountWait`, `updateStart` delete condition, doc.go, tests → G2.
- C4 `WaitingTask.AccountWait`, `BuildView`, `Ready`, battencli overview reason line → G3 (overview names account and forecast).
- C5 `AccountKeeper.ReserveAccount`, `AccountReservation`, `accountreserve.go`, `judgeAccountsOver` split, reservation `Hub`/`Worktree`/`Taken` → G1 (admit-and-reserve in one hold of the ledger lock).
- C6 `takeReservation`/`releaseReservation`, `reservedRow`, `launchRequest`, `Prepare` launch id via `cmp.Or` → G4 (id becomes `--launch` id, renewed), G7 (first launch takes reserved account).
- C7 `resolveSetting` dropping keep-held-auto-account → G6 (every fresh auto launch picks anew), G11.
- C8 `Spec.ResumeRunDir`, `CheckResume`/`CarryTranscript` signatures, relaunch/crash-resume/switch-relaunch callers, `recordedAccountLaunch`, `resumeConfigDir(runDir)` → G8 (resume stays on recorded account), G9 (default/unregistered record resolves afresh carrying transcript).
- C9 `SwitchAccount` rewrite (setting decides, run dir record rewritten, only row pick record written) → G10, G11. Removal of the sibling-switch shortcut and TwoSessions test is forced by C9.
- C10 claudeengine doc.go, dobbyengine template.yaml `account` comment, docs/overview.md, shuttleengine doc.go → G13 (closing doc sweep); forced by C5/C6/C8 as well.
- C11 `OpenLaunch` call and comment in command.go, fake engines in shuttlefake/fakes_test/gate_test, pickorder_test rename → forced by C6/C8/C1.
- No change traces to none.

**Per goal point → changes**
- G1 → C5. G2 → C2, C3. G3 → C4. G4 → C6 (partially, see finding 2). G5 → C2. G6 → C7. G7 → C6. G8 → C8. G9 → C8. G10 → C9. G11 → C7, C9. G12 → C1. G13 → C10 (claude template needed no change; it already describes letters, numbers and pacing).
- Exports (fresh-account relaunch for account-orch) → C8 (`CarryTranscript` with run dir).
- Added entry "Lettered accounts wait for config-version-skew" → no change needed; the diff writes no letter to a board entry or beam.yaml.
- Added entry "F15" → no change needed; it edits the record's Open risks, not the diff.

**Findings**

1. MEDIUM — scope — `internal/battencli/accountpick.go#AdmitTaskStart` (`keeper.ReserveAccount("", "")`, diff 003 line 111) — D10 (delivered whole by the Goal) says the reservation records the kind and model of the run's first row, by which the admission rates the session; dobby reserves with an empty kind and model, so the admission is judged on the account's own rate, not the first row's. The change description names this as a design decision (summary.md "Dobby reserves with no kind or model"), but no `Added after Discussion` entry records it. Evidence: diff 003 line 111; decision-record D10 "The reservation records its own id, its account, and the kind and model of the run's first row, by which D8 rates it."

2. LOW — scope — `internal/shuttleengine/claudeengine/sessionledger.go#recordLaunch` (`if !entry.LastActivity.IsZero() { delete(ledger.Reservations, launch) }`) — The Goal says "the first status line call removes it"; the code removes the reservation only at the first call that carries activity, and the diff keeps that. The summary states this as a deliberate departure ("not by the first call of any kind") without an added entry. The effect is limited (a taken reservation is renewed and lapses or drops at first activity; the launch is not double-counted while its entry has no activity). Evidence: sessionledger.go lines 146-147 (delete inside recordLaunch); summary.md design decisions; Goal "Delivers".

Tool calls: none (the inherited context held everything this lens needed).
Throwaway repositories: none created.
