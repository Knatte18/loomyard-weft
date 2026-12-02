```yaml
lens: walkthrough
outcome: reported
```

Task: walkthrough lens. I ran each decision of `decision-record.md` end to end on one concrete case.

**Walkthrough list**
- **D1:** Neve's prime `account: default` and an entry `account: 2`. Load reads them as `auto` and `B`, the walk renames them and adds `B` to the list, and no machine map is needed so `B` resolves to 2. Purpose met.
- **D2:** Neve upgrades with no registry, so the registry seeds from `~/.claude-account1` and `~/.claude-account2` and the retired key reads as absent. Purpose met.
- **D3:** On OSL46, `A` and `B` both map to 1, and a legacy `2` reads as `B` and runs on 1. Purpose met.
- **D4:** The desktop launcher runs `lym claude login 3` outside any hub. The login starts, but the session's status line meets no told worktree. Purpose met for the login; one side issue, finding 6.
- **D5:** Register 3, unregister 3, then `lym machine start` with a stale launcher. Purpose met.
- **D6:** Hub X held a block on account 2 at the upgrade, and the upgrade left every account with no machine-store reading. Purpose missed: findings 4 and 7.
- **D7:** A Discussion-Write launch runs on account 2: a call, an idle gap, a resume. Purpose met.
- **D8:** A morning run where the integer percentage had not ticked over a two-minute sample, then uneven sample spacing. Purpose missed: findings 1 and 2.
- **D9:** Neve with `A` (seven_day 81%) and `B` (five_hour 50%, 4h to reset) gives the right pick. Then an entry changed to `B` while an earlier `auto` pick's row stands. Purpose missed for the row: finding 5.
- **D10:** Dobby reserves R1 on account 2 for T5's first row and the first launch's status line runs. Purpose missed: findings 3 and 8.
- **D11:** The prime sets `account: A` and P1 sets `account: B`, so T5 under P1 resolves to `B`. Purpose met.
- **D12:** The prime's orch, rebuilt by reed on `default`, fails the check and is resumed on a picked account. Purpose met; it conflicts with D9's resume rule (finding 9).
- **D13:** The orch runs `lym claude account set B` from its own pane. Purpose missed: finding 10. A further side effect is finding 11.
- **D14:** T5's row on Neve is `{auto, 2}`, so the cell reads `auto → B`. Purpose met.
- **D15:** An account with no five_hour window and a stale seven_day reading. Purpose met.

**Findings**

1. **BLOCKING, design. D8 (`decision-record.md:118-125`): a measured zero rate admits every start.**
   - Case: an account sits idle overnight. One session runs two minutes in the morning, and the integer percentage does not tick, so the whole account measures a rate of 0. Every key now has a share of 0, the burn is 0, the forecast equals the used percentage, and dobby admits every waiting task in one pass. Each reservation also carries rate 0.
   - The cold cap of 2 applies only to an account with "no rate at all". This is exactly the board entry's scenario: five or six runs started at once, half the window gone in the first hour.
   - Fix: hold the cold cap until the rate rests on enough samples, such as a minimum active span or a minimum rise. Alternatively, put a floor under a per-session rate.

2. **MEDIUM, design. D8 (`decision-record.md:119`) against D7's spacing (`:108`): an unweighted mean overstates the rate.**
   - D7 appends a sample on a change at once and otherwise after a minute, so intervals are uneven. A mean of per-interval shares that ignores interval length overstates bursty rises.
   - Case: the true rate is 1 point per 7.5 min, 8 points an hour. Each tick lands about 30 s after the previous sample, giving 120 points an hour, and the minute samples between ticks give 0. The mean over one cycle comes to about 15 points an hour, nearly twice the true rate.
   - Fix: weight each share by its interval's duration, that is, the summed rise shares over the summed active time.

3. **MEDIUM, consistency. D8 (`:120`) and D10 (`:151`): a reservation holds no kind or model to rate.**
   - D8 adds each open reservation's rate to the burn, and a rate is keyed by kind and model. D10's reservation holds only "its own id and account", so the step that computes the burn has no key for it.
   - Fix: store the kind and model of the run's first row on the reservation.

4. **MEDIUM, design. D6 (`:96`) and D9 (`:135`): the upgrade starts every hub with no readings.**
   - D6 leaves the per-hub window readings unread, so right after the upgrade the machine store has no reading for any account. Every account is then cold and unread, and D9's first key, "the one whose seven_day window resets first", has no input. The record names no order for an account without a seven_day reading, which is also the normal state of a fresh store.
   - This repeats the failure D6's rationale cites: the scribe hub picked a nearly spent account because it had no readings.
   - Fix: seed the machine store once from the newest per-hub reading of each account, by `read_at`. Also state where an account with no seven_day reading falls in D9's order.

5. **MEDIUM, design. D9 (`:140`) and D11 (`:165`): a stored row cannot tell a hand pin from a pick.**
   - Case: T5 runs under an `auto` prime, and its first launch writes the row `{value: auto, account: 1}`. The operator then sets T5's entry to `account: B`. The next launch needs to know whether the row is a hand pin, which beats the entry, or only a pick record.
   - `accountRow` holds only `value` and `account` (`internal/shuttleengine/claudeengine/accountrow.go:18-24`). Every row an older build wrote through `rowAtLaunch` copies the setting's value and looks identical to a hand-set row.
   - The record names neither the field that marks a pin nor how an older row reads.
   - Fix: add a pin marker that only `lym claude account set` writes, and state that a row without it, an older one included, is not a pin.

6. **LOW, design. D7 (`:103-110`) and D4 (`:76`): a status line call outside a hub has no defined result.**
   - A login session started from D5's launcher runs outside any hub, using the number form. Its status line call has no hub to stamp.
   - Today `RecordStatusLine` refuses with no told worktree (`accountverbs.go:246-249`), so the login session's status bar would show an error.
   - D7 also does not say whether the `<account>` on the command line is the number or the letter. A machine-wide ledger needs the number.
   - Fix: state that a call with no hub records the reading machine-wide and stamps the launch with no hub, and that `<account>` is the number.

7. **LOW, design. D6 (`:96`): a block recorded before the upgrade protects only its own hub.**
   - The rule reads "the told hub's per-hub record". A block that hub X held before the upgrade is therefore invisible to hub Y on the same machine, and Y can pick that account until the block ends.
   - Fix: read every hub's per-hub record named in the machine's hub record, or move each hub's still-active block into the machine store on its first read.

8. **MEDIUM, consistency. D10 (`:152`) against D7 (`:103-105`): the status line carries no reservation id.**
   - D10 says the first launch "passes the id on its status line", whose first call removes the reservation. D7's command line has one id slot, `--launch <id>`, defined as "the launch's own id".
   - With no reservation id on the call, nothing removes the reservation. The run's first session is then counted twice, as a reservation and as an active launch, until the reservation lapses after 10 minutes.
   - Fix: add the reservation id to D7's command form for a run's first launch, or state that the first launch takes the reservation's id as its own launch id.

9. **LOW, consistency. D9 (`:139`) against D12 (`:176`) and D13 (`:188`): D9 counts one moving resume, but there are three.**
   - D9 says "the one resume that moves is the usage-limit relaunch". D12 and D13 each also resume the orch on a newly resolved account.
   - Fix: D9 names all three.

10. **MEDIUM, design. D13 (`:186-188`): the orch's own call kills itself.**
    - Case: the orch runs `lym claude account set B` through its own Bash tool. The verb writes `beam.yaml`, then relaunches the orch with a resume, which ends the session the verb is running inside.
    - The record does not say how the relaunch survives the end of its caller's process, or that the verb hands the relaunch to a process outside the session, such as dobby or beam-up.
    - Fix: state who carries out the relaunch and that it outlives the calling session.

11. **LOW, design. D13 (`:187`): copying the inherited account into task_account freezes it.**
    - Case: beam P1 sets no account and inherits the prime's `A`. `set C` on P1 writes `task_account: A` into P1's `beam.yaml`. A later change of the prime's account no longer reaches P1's tasks.
    - D13's bound, "the tasks' accounts stay as they are", does not mention this.
    - Fix: state the side effect in D13's bound, or write task_account only when the place itself set the account.

**Tool calls**
- One bash call:
  - grep of `resume.go`, to see whether a resume reuses the launch's settings and so its status line. My context had only the doc comment; the grep matched nothing.
  - `accountverbs.go:223-275`, `RecordStatusLine`'s body, to see what a call with no told worktree does. My context had only its signature line.

I created no throwaway repositories.
