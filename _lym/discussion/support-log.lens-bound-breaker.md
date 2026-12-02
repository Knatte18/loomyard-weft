```yaml
lens: bound-breaker
outcome: reported
```

Task: bound-breaker lens review of the claude-accounts-design decision record and support log.

**Findings**

1. **BLOCKING · D13: the cycle-request path cannot relaunch the orch on a new account.** D13 moves a running orch by asking the orch to relaunch "through the cycle-request path refresh uses, with a resume".
   - `internal/orchcli/refresh.go` writes `orchengine.CycleClear`, and its help says refresh is a "clear-cycle request". The cycle clears the same session at its next idle moment; it does not relaunch it.
   - The watcher's `Resume` relaunch (`internal/orchengine/restart.go:17-38`) is reached only from a usage-limited turn end in which the worktree switched account.
   - So after `lym claude account set B` in the prime, beam.account reads B, but the live orch stays on its old account until something else relaunches it. That is the exact fault the entry reports.
   - Fix: D13 has to name a relaunch that actually exists. Options: a new cycle mode that resumes the orch through `relaunchOrch`, or calling D12's beam-up compare-and-relaunch directly.

2. **MEDIUM · D12: refresh and distill are not relaunches.** D12 says "every orch launch, the first, a refresh or distill relaunch ... already resolves the orch's account; that stays."
   - Refresh is a clear cycle, per finding 1, so it never builds a new launch line.
   - The board entry's idea asks that a refresh or distill relaunch resolve `beam.account`.
   - If refresh stays a clear, an account change only reaches the orch at the next beam-up or usage-limit relaunch. The record should say so, or make the cycle relaunch when the resolved account differs.

3. **MEDIUM · D1: "No launch unsets CLAUDE_CONFIG_DIR" breaks for an account directory that resolves to `~/.claude`.**
   - `accountLaunch` in `accountenv.go` unsets the variable when `~/.claude-account<n>` canonically equals `~/.claude`. Its stated reason is that "setting it there would move Claude Code's `.claude.json`".
   - Counterexample: a machine whose `~/.claude-account1` is a symlink to `~/.claude`. D2's seed registers 1, and D1's rule would then export the default directory, changing where Claude looks for `.claude.json`.
   - The record needs to keep that unset or refuse such a directory at register. As written, D1 silently drops a guard the code holds.

4. **MEDIUM · D1 and D3: a legacy number is refused before the walk runs.**
   - The letter list defaults to `[A]`, and D3 refuses a letter the list lacks "wherever a setting or entry names it".
   - On Neve today the prime's beam.yaml or an entry holds `2`. D1 reads that as `B`, which is not in `[A]` until `hubreconcile`'s walk adds it.
   - Any load before the walk refuses: a dobby pass, a status-line call, or another process started by the new binary before `hubreconcile.Ensure` finishes. So does a value an older build on another machine writes after this machine's walk, such as `3` naming `C`.
   - D1's promise that "a value written by an older build still loads" therefore fails. A legacy number should be admitted as its positional letter even when the list lacks it, or the refusal should apply only to values written as letters.

5. **MEDIUM · D9: "a resume stays on the account its run directory records" contradicts the usage-limit switch.**
   - The switch relaunches a resumed session on another account. `accountrelaunch.go:63` calls `SwitchAccount`, then `Prepare`, which resolves the account again.
   - D9 also says the row is only "for display". Today `SwitchAccount` moves the row to steer the relaunch.
   - With D9 in force, either the limit switch can no longer move the session, or the row still drives a resume. The record should except the usage-limit relaunch from the resume rule and say what carries the new account, since the row no longer does.

6. **MEDIUM · D10: nothing links a dobby reservation to the launch that takes it over.**
   - The reservation is made at dobby start and keyed to the task. D7's status line call identifies itself only by `--launch <id>` and kind.
   - Nothing says how the first status line call finds the run's reservation, and the launch id does not exist when dobby reserves.
   - Without that link, a run holds both its reservation and its active entry for up to 10 minutes. The cold rule ("fewer than 2") then counts one run twice, and a second run is refused when it should be admitted.

7. **LOW · D8 and D10: sessions that are neither active nor reserved are invisible to admission.**
   - A running run's next-row session, or an operator's `lym claude run` session, has no reservation (D10 reserves only at run start). It also counts as inactive until its first status line call.
   - Two dobby admissions in that gap overshoot. The bound is not stated.

8. **LOW · D6: an active usage-limit block is lost at upgrade.**
   - "The per-hub records are left unread" drops each hub's `blocked_until`.
   - Counterexample: an account blocked until 14:00 reads as unblocked after upgrade. D9 then picks it, and the session hits the limit and switches again.
   - Reading a per-hub block once, as the registry seed does, would close this.

9. **LOW · D2: "seeds once" is not stated as once.**
   - If unregistering the last number leaves an empty or absent record, the next read re-seeds from the directories and registers every account again.
   - The record needs to say that an empty record is a present record.

**Held**
- D7's claim that lym writes the status line into each launch holds: both `Prepare` (`claudeengine.go:291`) and the hand-opened launch (`command.go:510`) write it.
- D12's beam-up compare holds for an orch without an `account.json`: it reads as `default`, differs from the resolved account, and relaunches.
- D10's two-hub reservation under the ledger lock holds on one machine. The cross-machine limit is already listed under Open risks.
- D5's launcher reconcile holds.
- The bound that a hand `lym batten run` pass is not paced holds.
- D4's interactive, non-print launch holds.
- PATTERN-config-layers' machine-file rule holds: D3's positional default writes no machine file.

**Tool calls**
1. Grepped the status line command sites, the orch restart modes and `accountrelaunch.go`. Context lacked the run-launch status line site and the source of the relaunch account.
2. Grepped `orchcli/refresh.go` and the cycle-request types. Context lacked what a refresh cycle does: a clear, not a relaunch.
