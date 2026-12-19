---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: consistency
    origin: handler
    location: _lym/landing/summary.md:10
    summary: "The '## Why four minutes' figures pool 98 re-execs, of which 75 predate the hold itself (0dbcebed4, landed 2026-12-18 20:10Z), so most of the measurement times a path with no hold and the 'behind a long pass in flight' attribution is false for them"
    fix: "In _lym/landing/summary.md, rewrite '## Why four minutes' (lines 10-31) to split the re-execs at the hold's start. Say that before the dobby ran passes in its own process (landed 2026-12-18 20:10Z, first re-exec onto it at 20:17:58Z), passes ran as separate processes, the re-exec did not wait for them, and no hold stood, so those re-exec times bound no hold. Recomputed from /home/knatte/Code/loomyard-LYMHUB/loomyard/.lym/beam/dobby.log and `git log --first-parent origin/main`: of the 98 re-execs with a landing before them, 75 fall before 20:18Z (58 within 3 minutes 47 seconds of a landing, 17 from 4 minutes 48 seconds) and 23 fall after. Make the 23 the basis of the choice: 17 within 3 minutes 27 seconds (207 s) of a landing, none between 3 minutes 27 seconds and 5 minutes 21 seconds, 6 from 5 minutes 21 seconds to 10 minutes 14 seconds (321, 324, 330, 331, 339 and 614 s), median 134 seconds. Keep the earlier 75 only as a figure marked as predating the hold, never as holds and never as 'behind a long pass in flight'. Keep the 62-minute re-exec's exclusion. The commit message carries the same pooled figures but cannot be amended; the landing message is built from summary.md, so the summary alone is the fix site."
  - id: F2
    severity: LOW
    class: consistency
    origin: handler
    location: _lym/landing/summary.md:5
    summary: "The summary turns landing-to-re-exec times into hold lengths by subtracting only the 26-second deploy, and from that claims every long hold now ends a minute sooner and a five-minute bound took about 20 seconds off; the hold starts later than that and the five-minute bound never ran on a measured hold"
    fix: "In _lym/landing/summary.md: (1) at lines 13-14 and 26-27, say a hold starts at the first tick that reads the binary replaced on two reads in a row, so its length is the landing-to-re-exec time less the deploy and up to two probe intervals (`notice_probe_s`, 30 seconds by default), and drop the single-figure conversions 'about 3 minutes 20 seconds of hold' and 'about 4 minutes 20 seconds of hold' or give them as ranges; (2) at line 5 replace 'lets every run's next pass go a minute sooner' and at line 31 'ends every long one a minute sooner than five minutes did' with wording that a hold standing past four minutes ends at four, up to a minute sooner than under five; (3) at lines 28-29 make 'a five-minute bound took at most about 20 seconds off them' conditional (would have taken), since the five-minute bound ran only from the 2026-12-19 11:29:57Z re-exec and no measured hold ran under it."
---

### [MEDIUM] The measurement pools re-execs from before the hold existed

**Location:** `_lym/landing/summary.md:10`

**Issue:** The summary and commit f5b6f279e measure 98 landing-to-re-exec times from 2026-12-16 to 2026-12-19 and read each as an upper bound on a hold, with the long group described as "behind a long pass in flight".
The hold and the re-exec's wait for passes in flight were added by 0dbcebed4 ("Run the dobby's batten passes in its own process", committed 2026-12-18T21:10:38+01:00); its message states the re-exec now waits for passes and that no pass starts while the binary reads replaced.
Before it, passes ran as separate `lym batten run` processes and no hold stood, so the 75 re-execs before 2026-12-18 20:18Z time a path the changed code never ran.
That is the rubric's "A measurement that skips the changed path".
I recomputed the pairs from the prime dobby's log and main's first-parent landings and reproduced the writer's pooled counts (98; 72, 3, 0, 22, 1; median 81 s).
On the 23 re-execs under the hold, the split still holds: 17 end within 207 s of a landing, 6 stand from 321 s, none between.
So the four-minute choice survives, but the stated basis and the causal attribution do not.
The record's parent entry asked for the earlier days' re-exec lines to be used, so the fix keeps them but labels them, rather than dropping them.

### [LOW] Hold lengths and the "a minute sooner" claims rest on too small an offset

**Location:** `_lym/landing/summary.md:5`

**Issue:** `holdsPassesForReexec` starts the bound at the first tick that reads the binary replaced, and `selfexec.Watcher.Replaced` reads replaced only on two consecutive reads (`internal/selfexec/selfexec.go:102-129`).
Ticks fall at least every `notice_probe_s`, 30 seconds by default (`internal/relayengine/paths.go:19`), so a hold starts between the deploy and about a minute after it, not 26 seconds after the landing.
The summary's "about 3 minutes 20 seconds of hold" and "about 4 minutes 20 seconds of hold" subtract only the deploy.
For the shortest long re-exec under the hold, 321 s, the hold is roughly 3 minutes 55 seconds to 4 minutes 55 seconds, so it is cut by less than a minute, perhaps not at all.
"Ends every long one a minute sooner than five minutes did" and the opening "go a minute sooner" therefore overstate the gain for holds that end between four and five minutes.
"A five-minute bound took at most about 20 seconds off them", and the commit's "which five minutes barely shortened", describe a bound that never ran on a measured hold: it was live only from the 11:29:57Z re-exec on 2026-12-19.
No short hold is cut either way, since the longest short re-exec under the hold, 207 s, bounds its hold at about three minutes.

## Focus verdicts

- Measurement basis: the hold-start and hold-end lines since 0809ebc34 were used (summary lines 33-36: the 1m2s hold ended by a further deploy and the 29 s fresh hold, both matching the log at 11:34:40Z to 11:36:15Z). The re-exec lines were used too. The stated split reproduces from the log and landings, and it holds on the subset under the hold; see F1 for what the pooled figures mix in.
- What the figures measure: the gap between landing and the hold's start is the deploy plus up to two ticks. It does not move any short hold past four minutes, but it puts the shortest long holds near four minutes; see F2.
- Claims: "leaves every short hold alone" holds. "Cuts each long one" holds on the hold-regime data within the tick uncertainty of F2. "Which five minutes barely shortened" is counterfactual (F2). The new `reexecHoldBound` comment, that the bound sits between the short holds and the long ones a long pass in flight causes, matches the hold-regime data and `holdsPassesForReexec`. It is no defect.
- Scope: the figures land in the commit message and the summary's `## Why four minutes`, as the record's parent entry asks. They are specific enough to support four minutes once F1 restates their basis.
- `passes_test.go`: the first hold is held at 3m0s, below the bound. The fresh hold is still held at 3m10s from its own start and 6m30s from the first start, so a bound that did not restart would fail. It lifts at 4m20s. Both sides of the four-minute bound and the fresh bound are exercised, and the log lines match the code. No check was loosened.

## Rejected

None of the three lens forks raised a finding, so there is nothing to reject.
