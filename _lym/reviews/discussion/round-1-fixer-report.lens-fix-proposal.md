```yaml
lens: fix-proposal
outcome: reported
```

Lens: fix-proposal. I challenged each review proposal the fixer carried out as proposed and built cases where the proposal itself is wrong.

1. **MEDIUM. D8 rate (F7, carried out as proposed).** The changed text is "A key's rate for a window is its summed share of the rise over the rate span divided by the time the key was active in that span". This counts the burn twice when launches of one key run side by side.
   - Case: two producer/opus launches run together for one hour and the account rises 16 points.
   - D8 gives each launch a share of 8, so the key's summed share is 16.
   - The key was active for one hour of wall time, so its rate is 16 points an hour.
   - D8's burn then adds that rate once for each active launch: 2 × 16 = 32 points an hour against a true 16.
   - The forecast overshoots in proportion to how many launches of one key run together, so it refuses starts the window could carry.
   - Evidence: D8 shares "equally among the launches active at the later sample", and "burn … is the sum of the rates of its active launches". To be consistent, the divisor must be launch-time: the summed active time of the key's launches.

2. **MEDIUM. D8 evidence floor (F3, carried out as proposed).** The changed text is "the first key whose active time within the rate span reaches the minimum active time, 15 minutes, gives the rate" together with the cap that applies only to "an account none of whose keys reaches the minimum active time". This still lets one dobby pass admit without bound, which was F3's premise.
   - Case: an account is at 10%. One launch was active (its activity stamp kept moving) for 20 minutes on light work, and the percentage did not tick.
   - The account-level key reaches the 15-minute minimum with a rate of 0.
   - Each waiting task's kind-and-model and kind keys lack evidence, so each falls back to the account key's rate of 0.
   - The added rate is 0, the forecast stays at 10%, and the cap of 2 does not apply because one key has the evidence. Every waiting task is admitted in one pass.
   - Each reservation adds nothing to the burn ("one with no rate adds nothing"; a rate of 0 adds 0), so nothing stops the run of admissions within the pass.
   - Evidence: D8's admission rule, and the D8 tier0 criterion, which tests only "a rise of 0 over less than the minimum active time".

3. **LOW. D13 Bound (F11, carried out as proposed).** The changed text is "that of each beam below that sets no account, whose orch D12 relaunches at its next beam-up". This is false when the change is to `auto`.
   - Case: the prime moves from `A` to `auto`. An inheriting beam's orch is running on A, which is registered, logged in and unblocked.
   - Under `auto`, D12 checks only usability ("the launched account must be a registered, logged-in, unblocked account of one of the hub's letters"), so the orch passes and is left alone. Nothing relaunches it.
   - The bound should say a beam below's orch moves only when its launched account fails D12's check under the new setting.

4. **LOW. Open risks line on pre-change sessions (F10, carried out as proposed).** The changed text is "it counts as burning nothing until it ends or relaunches". It states only half the effect F10 named.
   - D8's new rule attributes a rise between two samples that both hold an active launch.
   - So a pre-change session burning beside one new launch has its whole burn charged to that new launch's key.
   - That key's rate is overstated for as long as the old session lives, and it persists over the rate span.
   - Evidence: D8 "shared equally among the launches active at the later sample". The F10 summary says D8 "spreads their real burn over the launches it sees", and the new risk line does not say so.

Throwaway repositories created: none.
Further tool calls: none.
