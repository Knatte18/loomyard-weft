```yaml
lens: fix-proposal
outcome: reported
```

Task: check, through the fix-proposal lens, the reviewer proposals the fixer carried out as proposed.

**Proposals fixed as proposed that I checked:** F1, F3, F4, F6, F7, F8, F9, F10, F11, F14, F16, F17, F20. Where the reviewer offered alternatives, I also checked the option the fixer picked for F2, F12, F13 and F15.

1. **BLOCKING. D2's index-change definition (F7) refuses `conflict-resolved`.**
   - Changed text: "An index change is an index that differs from the worktree branch's HEAD tree when the session ends".
   - The conflict session runs during a merge that is in progress. Its index holds the merge's staged clean paths and unmerged entries before the session starts, and D6 says the session "neither stages nor commits".
   - So at session end the index still differs from HEAD's tree. The recorder refuses to save the very recording D6 needs.
   - Evidence: D6 `conflict-resolved` and D2's refusal list, both in the decision record.
   - The definition needs to compare the index with its state when the session started, not with HEAD.

2. **MEDIUM. D7's spent-row bullet (F14) is false for one row.**
   - Changed text: "With one fix attempt each, these rows pin the fixer's spent end".
   - `ACulpritLeaderWithNoAttemptLeftStopsWithNoFixer` runs on `spentFixerSeats` with `FinalizeFixAttempts = 0` and asserts `seats.runs != 0` fails, so no session runs at all.
   - That row needs the world with no recording, not `fixer-spent`.
   - Evidence: `internal/loomcli/finalize_queue_integration_test.go:1865-1876`.

3. **MEDIUM. The `fix-review-approved` world (F13) turns `ARunWithAFixerChangeLeadsNoBatch` from a stop into a landing.**
   - Changed text: D7's fix-review bullet and the D6 scenario.
   - On approval, `letThrough` returns nil and the landing goes on. With gate `true`, run one would land.
   - The row today asserts a landing stop and "want neither landed", so its pin on the stop is lost.
   - After the move, no queue-level row pins a fix review that does not approve. D7 does not state this bound.
   - Evidence: `internal/landingshed/finalize.go:1427-1433` and `:1461-1463`; queue test `:503-520`.

4. **MEDIUM. Routing the input sleeps through the runner's clock (F10) does not fit the code as stated.**
   - Changed text: D3's runner seam, "its send settle and pane-probe sleeps, which go through the clock `shuttleengine.Runner.SetClock` sets".
   - `inputSleep` is called from the free functions `requireReadyAgentPane` and `playInputsSent`, which have no runner receiver.
   - The seam means passing a sleep or clock parameter through those functions and every caller. D3 names neither the functions nor any caller outside the runner.
   - Evidence: `internal/shuttleengine/run.go:1606`, `:1699`, `:1614`, `:1711`.

5. **LOW. D3's provider-file bound (F4) contradicts D4's derived forms (F9).**
   - Changed text: "its registry entry, both named by the recorded session id".
   - D4 says the registry file's name derives from the pid. The registry is read by entry content: a `pid` field, matched by session id.
   - The bound should select the registry entry by the session id it holds, not by its name.
   - Evidence: `internal/shuttleengine/claudeengine/resume.go:32` and `:166-169`; D4's derived-forms bullet.

Further tool calls:
- One Bash call read four things my context lacked:
  - `go list -deps` for an import cycle between `hubforge`/`fabricengine` and `mergeresolve`. It printed nothing because I used the wrong hubforge path, so the question is unsettled.
  - `resume.go`'s registry fields, for how registry entries are named.
  - The functions around `inputSleep`'s call sites in `run.go`, for whether they reach a runner clock.
  - `letThrough` in `finalize.go`, for what an approved review leads to.
