---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/gateslot/chooser.go#runHistory.expected
    summary: Once this machine's own runs of a key age out, its figure falls back to its short runs of the tier under other keys, about 8 s, so a whole Finalize tier2 run that the farm does in about 100 s goes local again; the same fallback gives the farm a 7 s figure that goes out as the lease's ExpectedSeconds and hides how busy the farm is
    fix: "In internal/gateslot/chooser.go, change runHistory.expected so the order is: the host's own recent runs of the tier and gate key (at least historyMinRuns of them), then the other host's recent runs of the tier and gate key (at least historyMinRuns), then the host's recent runs of the tier under every key, then the other host's. Split hostFigure into a same-key step and an any-key step to do this. Update the ChooseMachine doc's fallback lines (\"With fewer than 3 such runs ...\" and \"Then comes the other host's figure ...\") and internal/gateslot/doc.go's line \"It falls back to every key of the tier, then to the other host's figure.\" to the new order. In internal/gateslot/chooser_test.go TestChooseMachine: (a) in RunsStartedOverADayAgoCountAsNone the farm now takes this machine's card figure, so set wantFarm and wantFarmRT to 350 * second; the finishes tie, so want stays MachineFarm. (b) FewerThanThreeOfTheKeyTakeEveryKeyOfTheTier would now take the farm's card figure, so move the farm's three runs to another key (runs(farm, \"batch\", 3, 50)) so the row still pins the any-key step. (c) Add a row for the mirror case: records runs(local, \"card\", 3, 350) with Start 48 h ago (via withRecord), runs(local, \"batch\", 3, 7) and runs(farm, \"card\", 3, 100), local LocalQueue{Slots: 1}, farm idleFarm(1). Want MachineFarm with wantLocal, wantFarm, wantLocalRT and wantFarmRT all 100 * second. At HEAD that row picks MachineLocal at 7 s. Unverified: that no other row's expectations move under the new order. Check each row whose host holds fewer than 3 runs of card."
  - id: F2
    severity: MEDIUM
    class: consistency
    origin: lens:code-affected-set
    location: _lym/landing/summary.md:5
    summary: The Cause section's claims do not hold against the run log. It says every weighing before 08:52 picked this machine, but septim ran whole finalize tier2 runs at 08:43, 08:48 and 08:49. It cites weighings in the run log when no record before 10:00 holds one. And the stale figure was replaced that morning, not held until the 14-day retention.
    fix: "Rewrite the Cause section of _lym/landing/summary.md. (1) State that the farm's finalize tier2 figure came from its three runs of 2026-12-02 18:20–18:33 (458 s, 456 s, 1241 s, each with hundreds of failures), and that rebuilt weighings against this machine's 331–356 s kept the whole runs of 2026-12-04 from 07:24 to 08:38 here. (2) State that once this machine's slots were busy, septim took whole runs at 08:43, 08:48 and 08:49, and its figure dropped below this machine's. The lock-out therefore lasts while this machine's wait stays short, not until retention. (3) Replace \"Every weighing in the run log\" with wording that says the weighings were rebuilt from the run records, to match the Design decisions bullet. (4) Say the about-100 s figure comes from septim's five whole finalize tier2 runs of 08:43–09:02 (82–158 s). Delete the sentence \"It would have held until the run log's 14-day retention dropped those three records.\" The commit message makes the same retention claim. The summary is the site the fixer changes."
  - id: F3
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/gateslot/chooser.go#Placement.localWait
    summary: A local holder or waiter whose tier had no run on either host in the last day now gets an expected run time of 0. Its slot reads as freeing now, which understates this machine's wait. Before the diff its older figure counted, and tier3 and tier4 go whole days without a run.
    fix: "In internal/gateslot/chooser.go ChooseMachine, also build retained := newRunHistory(p.Records, p.Host, time.Time{}), and pass it to localWait in place of the bounded history. Keep the bounded history for localRun and farmRun. A holder's figure only makes this machine look busier, so an old one keeps no run off the farm. Add one line to the ChooseMachine doc's wait paragraph: a holder's and a waiter's run times count every retained run, whatever its age."
  - id: F4
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/gateslot/doc.go:81
    summary: The package doc says a figure from before a setup change cannot keep runs off a host, but a figure from runs under a day old still does for up to a day.
    fix: "In internal/gateslot/doc.go, replace \"so a figure from before a change to a host's setup cannot keep runs off that host.\" with \"so a figure from before a change to a host's setup keeps runs off that host for at most a day.\""
---

The diff bounds the chooser's run history to runs that started within a day of the weighing.
It targets the cause the decision record asks for: a stale slow figure for a host, which no run there refreshes.
The run log bears that cause out for 2026-12-04 07:24–08:38.
At that time the farm's only finalize tier2 runs were the 458/456/1241 s runs of 12-02 evening, against this machine's ~340 s.
With the bound, those runs age out, so the aim's case now picks the farm.
After 08:43 the farm's four whole runs of 82–158 s become its key figure.

### [MEDIUM] The any-key fallback makes the bound swap one lock-out for its mirror

**Location:** `internal/gateslot/chooser.go#runHistory.expected`

**Issue:** `hostFigure` falls back from a host's own runs of the key to its runs of the tier under every key, before it tries the other host.
Before the diff that fallback was rare, since the whole retained log usually held three runs of the key.
Under the bound it applies whenever a host ran a key fewer than three times in the day.
Once whole Finalize tier2 runs go to the farm, this machine's own finalize runs age out within a day.
Its figure then becomes the median of its targeted tier2 runs.
The run log holds 182 local non-finalize tier2 runs of 12-02 to 12-04, with a median of 7.8 s.
The next whole run is weighed at ~8 s here against ~100 s on the farm and goes local, until this machine again holds three finalize runs within the day.
That breaks the decision record's aim that the run picks the farm unless the farm is down or busier.
The same fallback gives the farm a 7 s figure for a whole run, which the new row pins as `wantFarmRT`.
`startWait` sends that figure as the lease's `ExpectedSeconds` (`internal/gatecli/farmchoice.go:282`).
Every other weigher's `farmWait` (`chooser.go:287`, `:298`) then expects the farm to be free in seconds, so it misjudges the "busier than Neve" half of the aim.
Trying the other host's figure for the same key before other keys of the tier fixes both effects.

### [MEDIUM] The change description's account of the cause does not match the run log

**Location:** `_lym/landing/summary.md:5`

**Issue:** The record files `20261204T074519Z`, `20261204T075123Z` and `20261204T075135Z` hold whole finalize tier2 runs on septim, each with about 40,000 tests discovered.
They started at 08:43:28, 08:48:45 and 08:49:40, so not every weighing before 08:52 picked this machine.
By 08:52 those three runs had displaced the 458 s figure, so it did not hold until retention.
"Every weighing in the run log" also contradicts the summary's own note that no record holds such a weighing.
The first `placement` field in the log appears at 10:00, and those records carry the `gate.tiers.tier2.farm is false` cause with no weighing.
The commit message repeats the never-ran and 14-day claims.
The diagnosis the fix rests on, the 07:24–08:38 picks, still stands.

### [LOW] Holders of tiers with no recent run read as freeing now

**Location:** `internal/gateslot/chooser.go#Placement.localWait`

**Issue:** `localWait` asks the bounded history for each holder's and waiter's run time.
A tier that ran on neither host in the last day gets 0, so its held slot counts as free now.
The run log shows tier3 runs on only 11-29 and 12-03, and tier4 runs that are missing on whole days.
That understates this machine's wait and leans the pick toward it.
The diff's stale-figure reasoning does not apply to a holder's figure, which can only make this machine look busier.

### [LOW] The package doc overstates what the bound guarantees

**Location:** `internal/gateslot/doc.go:81`

**Issue:** "cannot keep runs off that host" is false within the day the bound allows.
The `historyMaxAge` comment states the bounded effect correctly.

## Focus verdicts

- Aim and other causes: the stale figure is the one cause the code and the pre-09:02 records show for the 07:24–08:38 local picks.
  The bound still allows a stale figure to hold for up to 24 h.
  The fallbacks open the mirror lock-out in F1.
- Reach of the bound: run times and `ExpectedSeconds` are covered in F1, holders and waiters in F3.
  With both hosts lacking runs, every figure is 0 and an idle farm wins the tie.
  That bears out the summary's claim for an idle hub.
- `Placement.Now` and `RunRecord.Start`: the only production caller sets `Now` from `time.Now` (`internal/gatecli/run.go:576`).
  Local and farm records take `Start` from this machine's clock (`tierrun.go:402`, `farmattempt.go:532`).
  The zero-`Start` records, build and carried, are filtered anyway.
  No tier's timeout lets a run span the bound.
- The new row fails at the review base: the farm's 458 s beats nothing against 350 s, so the base picks local.
  The existing rows' records now start an hour back and still check what their names say.
- Merge danger: the diff changes no record format, no config meaning and no outward push, so `two-way` holds.
  `gate` covers a changed machine choice.
- Docs: no repository doc or spec describes the derivation beyond the package and function docs.
  F4 covers the one overstatement.

## Rejected

- Code-tests and code-scope lenses: no findings to judge.
- Affected-set finding 3 and correctness finding 2 (the 7 s `ExpectedSeconds`): kept, merged into F1, whose fix removes them.
