```yaml
lens: walkthrough
outcome: reported
```

Task: walkthrough lens. I ran one concrete case through each decision's mechanism and checked whether the end state meets the decision's purpose.

**Findings**

1. **BLOCKING — D8, and through it D9 and D10.** Projecting the burn up to the seven_day reset almost never admits a session, so dobby would stop starting runs.
   - Case: an account at 50% of seven_day with 120 hours to its reset, and one active launch measured at 1 point an hour of that window.
   - Forecast: 50 + 1 × 120 = 170%, well past 85%. Any measurable rate times days of time left goes past the target.
   - D8 makes every window with a reading binding. D10 refuses a start unless some account admits it, so every account soon refuses and dobby starts nothing.
   - D9's fallback to "most room" only covers sessions of a running run, not new starts.
   - This misses the operator's purpose: the weekly window is meant to order the pick (spend first what resets first, within the five-hour pacing), not to gate starts.
   - Fix: only five_hour gates admission. seven_day only orders the pick, or is bounded by a projection horizon such as the five_hour reset, never the weekly reset.

2. **MEDIUM — D1 with D3.** A legacy number is read as a letter the hub list does not have, so the old-value tolerance refuses itself.
   - Case: Neve before the walk. The prime's beam.yaml says `account: 2`, and claude.account_letters is the default `[A]`.
   - D1 reads `2` as `B`. D3 then refuses `B`, since the list lacks it, wherever a setting names it.
   - So "a value written by an older build still loads" holds only after `hubreconcile`'s walk has added `B`.
   - The same happens for any task entry whose `account` is 2.
   - Fix: a letter produced by legacy reading counts as listed, or the hub's letter list defaults to the letters its legacy values imply.

3. **MEDIUM — D10 with D9.** The reservation is taken on one account, but the launch then picks again and may land on another.
   - Case: an `auto` task. Dobby's admission finds account 1 admits the start and reserves on it. The run's first launch then picks anew under D9 and may take account 2.
   - Account 1 keeps a reservation nobody uses, and D8 counts it until it lapses after 10 minutes.
   - Under the cold-start rule (fewer than 2), that stale reservation blocks a real start.
   - Also, the reservation is keyed by the task, while the status line carries only `--kind` and `--launch`. Nothing in D7 or D10 says how the first status line call finds the task's reservation to take it over.
   - Fix: carry the reservation's account and id into the run's first launch, so the launch keeps the reserved account and the reservation is keyed by the launch id. Or reserve against the setting and let the launch's pick consume it.

4. **LOW — D1 with D9.** A launch with no worktree has no hub letters to pick among.
   - D1 says an engine told no worktree resolves `auto` over the machine's registry.
   - D9 defines the pick only "among the hub's letters, one per distinct number".
   - No hub means no letters, so this case has no pick rule. D9 should state the pick over registered numbers when no hub is told.

5. **LOW — D14 with D9.** With a pick per session, one worktree runs on several accounts at once.
   - Case: a Code-Review reviewer fan, with sessions picked onto A and B at the same time.
   - The row keeps only "the latest pick", so the board shows `auto → B` while A also runs sessions for the task.
   - The purpose, "always shows the account a running task uses", is met only partly. The record should say the cell shows the latest session's account.

**Walkthrough list**

| Decision | Case used | Purpose met? |
|---|---|---|
| D1 | Prime's beam.yaml `default`, then a fresh launch | Met; the read of `2` is broken by finding 2 |
| D2 | Neve with `~/.claude-account1` and `~/.claude-account2`, no registry yet | Met: seeds {1, 2}; unregister leaves the directory |
| D3 | OSL46 with A→1 and B→1 | Met: both letters resolve to account 1 |
| D4 | `lym claude login` with no account and stdin not a terminal | Met: refuses and names the forms |
| D5 | Register 3 | Met: adds `lym-account-3`; machine start reconciles |
| D6 | Scribe hub and lym hub on account 1 | Met: one shared record, so the scribe pick sees lym's reading |
| D7 | A run producer's launch | Met: run launches already write a status line per launch at `claudeengine.go:291`, so `--kind` and `--launch` have a site |
| D8 | five_hour at 50%, 4 hours left, 8 points an hour per run | five_hour met; seven_day broken (finding 1) |
| D9 | Accounts 1 and 2 both admitting | Met for the order |
| D10 | Two hubs on one machine | Not met (findings 1 and 3) |
| D11 | Task under a beam with task_account=B and account=A | Met: task gets B, the beam's orch gets A |
| D12 | Prime orch launched on `default`, rebuilt by reed, setting now `auto` | Met: `startOrch` today leaves a live strand alone, and D12's comparison adds the relaunch |
| D13 | `set B` in the prime | Met: the resume path already copies the transcript to the new account |
| D14 | `auto` task whose row picked B | Met, except finding 5 |
| D15 | Account with no five_hour reading | Met: shown as absent |

**Tool calls**
- Grepped the callers of `statusLineCommand`, `addStatusLine` and `writeOpenFiles`, and read the status line helpers in `settings.go`. My context did not show whether run launches, not only hand-opened sessions, get a per-launch status line (D7).
- Grepped `orchcli/start.go` for how `startOrch` treats a live strand. My context had only the agent's summary, not what happens to an orch that is already live (D12).
