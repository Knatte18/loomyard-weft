Task: check that the round-3 changes to the decision record agree with the sections around them (fix-consistency lens).

1. LOW. Scope's In list, line 19: "and a launch check that refuses a tent that can read one". D4 now has three checks: launch, code-run and revival. The Scope line still names only the launch check, so it lags D4's revised check paragraph and Bound ("probes at every session launch, code run and revival").

2. LOW. The support log keeps a section per round in `_lym/discussion/support-log.md` (line 131 onward): "### Round 2", for example, records each fix and what it read. No Round 3 section records F6 or F7 or the code they rest on (`stepLocked`, `Shed.Step`'s lock release, `resumeFromRunState`, `Check.Writable`). The Round 2 F2 line still reads "the old place's window is a declared departure from `PATTERN-tent-exits`", which D4 now contradicts. That line is history, but no later entry corrects it.

Every other changed passage agrees with its neighbours:
- D1's landing bullet matches D1's Bound line 134 and the tier0 criterion's `blocked` halt.
- The dropped Open risks line leaves no dangling reference.
- The tier1 criterion's revival row matches D4.
- The quoted carve-out matches the `PATTERN-tent-exits` entry under PATTERN changes word for word.

Throwaway repositories created: none.

Tool calls:
- grep of `_lym/discussion/support-log.md` for the run lock, Finalize, the departure and revival terms: my context did not hold the support log, which the fix's write surface includes.
- sed of support-log lines 128–150: to read the Round 2 entries the grep pointed at.
