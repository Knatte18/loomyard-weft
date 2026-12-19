---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: consistency
    origin: lens:code-affected-set
    location: docs/research/area-trial-sandboxes-round-3.md:16
    summary: The diff adds the third rerun to this study's index entry but not to the report's own preamble outcome, against PATTERN-research-preamble.
    fix: "In the yaml preamble of docs/research/area-trial-sandboxes-round-3.md, after the outcome line `  a second rerun is green on `sbone` and `lyt` and red on `cs` at the tented tests (trial-step3-rer-1b9c97-decisions);` (line 16), insert the line `  a third rerun is green on `cs` (trial-step3-rer-c9a015-decisions);`, so the preamble matches the clause the diff added to its index entry at docs/research/README.md:413. Leave the closing `nothing has yet acted on the other findings.` line and the rest of the report as they are."
  - id: F2
    severity: MEDIUM
    class: consistency
    origin: lens:code-correctness
    location: docs/research/trial-step3-rer-c9a015-decisions.md:26
    summary: The Setup says the installed lym was built from 0bcba8d75, but it was replaced mid-run at 09:49:35 by a build of ede59689a, and the report does not name that set-up change.
    fix: "Replace the first Setup bullet (lines 26-27) with text stating that the run started under the installed lym, which the writer read as built from `0bcba8d75`, and that the installed binary was replaced at 09:49:35 by a clean build of `ede59689a`, which also holds tenter v0.13.1 and has `e9d520791` under it; drift verify, code review, the fix round, describe and finalize ran under `ede59689a`. Evidence: `go version -m /home/knatte/go/bin/lym` gives vcs.revision ede59689a073 and vcs.modified false, the binary's mtime is 09:49:35 UTC, and the cs hub's `_bolt` commit `3b29bc3` at 09:49:36 reads `lym: seed specs (ede59689a073 production /home/knatte/go/bin/lym)`. Unverified: which commit the binary before 09:49:35 was built from, since it no longer exists; keep the writer's `0bcba8d75` as its own reading. Keep the preamble's `commit: 0bcba8d75` and add nothing to the preamble."
  - id: F3
    severity: LOW
    class: consistency
    origin: lens:code-correctness
    location: docs/research/trial-step3-rer-c9a015-decisions.md:56
    summary: The 34 entries the report counts as tenter starts are checks of a tenter start, which leave out the tented gate starts.
    fix: "Change `The run's archived traces hold 34 tenter starts, and each one ended.` to `The run's archived traces hold 34 checks of a tenter start, and each one ended.` The trace lines read `tenting: spawning a check of a tenter start` and `tenting: the check of a tenter start ended`, logged only by `runCheck` in internal/tenting/tenting.go:817-821. The tented gate calls whose `lym tenter:` notices appear in the verify logs are not among them."
---

The diff is documentation only.
It adds one research report and updates the outcome of the second rerun's report and three index entries.
I judged it against the board entry under `## Goal` in the decision record, which has no `Added after Discussion` entries and no rulings.
Every step and the `## Report` request are covered or their departure is stated:

- step 1 is covered, with the hand-edited approved grants file;
- step 2 is covered: the board entry was removed through `lym sandbox` and the pair by the hub's orch;
- step 3 is covered;
- step 4 is covered, with a new slug;
- step 5 did not arise.

I checked the report's figures against the `cs` hub's archived verify logs, its traces, the shared tenter event log and the hub's `_bolt` history.
They agree except where the findings say:

- the four test calls (90/90 in 5.8 s, 90/90 in 7.5 s, 147/147 in 2.3 s, 3/3 in 2.5 s);
- no `SocketException`;
- the 14 enforced `session_bytes` events of 16396 to 17021 bytes between 09:47:27 and 09:53:15;
- no refusal event;
- the `tenting: true` edit at 09:46:42;
- the board removal at 09:46:44;
- the grants edit at 09:44:27, before any step;
- `a751c9b` at 09:53:20 UTC;
- the `.claude` notice word for word.

### [BLOCKING] Area report's preamble outcome lags its index entry

**Location:** docs/research/area-trial-sandboxes-round-3.md:16

**Issue:** The diff extends this study's index entry at `docs/research/README.md:412-413` with "a third rerun is green on `cs` (`trial-step3-rer-c9a015-decisions`)".
The report's own preamble `outcome` still ends at the second rerun.
`PATTERN-research-preamble` says a change that acts on a study "updates the report's preamble and its index entry in the same change".
The diff did that for `trial-step3-rer-1b9c97-decisions.md` but not here, so the preamble and the index entry now disagree.
The preamble test checks only that the status opens the outcome, so no gate catches this.

### [MEDIUM] Mid-run reinstall of lym is not named

**Location:** docs/research/trial-step3-rer-c9a015-decisions.md:26

**Issue:** The report says the installed `lym` was built from `0bcba8d75`.
The installed binary now reports `vcs.revision=ede59689a073…`, with `vcs.modified=false` and an mtime of 09:49:35 UTC, which falls inside the drift verify step.
`cs`'s `_bolt` commit `3b29bc3` at 09:49:36 seeds specs from `ede59689a073`.
`ede59689a` descends from `0bcba8d75` and also carries `e9d520791` and tenter v0.13.1, so the step 1 result stands.
But most of the run, from drift verify through finalize, ran on a binary the report does not name.
The report thus claims agreement across a set-up difference it leaves out.

### [LOW] "34 tenter starts" counts checks only

**Location:** docs/research/trial-step3-rer-c9a015-decisions.md:56

**Issue:** The 34 trace entries are `tenting: spawning a check of a tenter start` and `tenting: the check of a tenter start ended`, which only `runCheck` logs (`internal/tenting/tenting.go:817-821`).
The tented gate calls of each verify log, which print `lym tenter:` notices, are not among them.
The shared event log holds 56 `start` events in the run's window.
"34 tenter starts" therefore describes a subset as the whole.

## Rejected

- **The `by:` model line.** No record I could read names the writer's model: the darn manifest under `.lym/shuttle/manifests/` carries a role and no model. That is no evidence against the line, so it is not raised.
- **"the tent now allows local TCP" in the index and the second report's outcome.** `e9d520791` changes the shipped policy to `local_tcp: allow`. The new report's Setup and its first finding name the hand edit of each hub's approved file, so the clause is accurate and links where the qualification lives.
- **"every test tier the run called passed inside the tent" and "ran every .NET test".** `cs`'s `gate.yaml` splits the tests into tier0 (`Category!=Slow`) and tier1 (`Category=Slow`), and both ran tented and passed. tier2 is `manual: true` and reruns the fast tests with their own build, so no test was left out.
- **"green on `cs`".** Its source is that the run landed, its tests passed and no start was refused, all under a hand-approved hub policy that the report states. The wording is no stronger than that.
- **Load "during each call".** The board entry asks for the load during each call. The report gives the 20-second samples nearest each call and names each call's own time beside its sample, so the gap is visible and not misstated.
- **`tent-session-bytes-overrun` "in flight".** Its board entry is running at Darn-Write, so the claim holds.
- **Code-scope lens.** It returned no finding: every change traces to the Goal or is forced by it.
