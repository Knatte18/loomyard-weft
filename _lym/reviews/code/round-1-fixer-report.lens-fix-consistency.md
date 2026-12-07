```yaml
lens: fix-consistency
outcome: reported
```

Task: fix-consistency check of the fix's change set against its surroundings.

**MEDIUM: `_lym/landing/summary.md` still describes the behaviour from before the fix (the fix left this file unedited).**

- Lines 20-21 say the seam "takes the child status file's write time as the start of the stop". `arbiterHoldsChildStop` now takes `since` from batten's recorded episode, through `battenshed.StopEpisode`. It falls back to the file's write time only when no episode of that state is recorded.
- Line 29 says the run watch "passes no 'arbiter first seen off' time to `StopHold`, since it keeps no such memory". It now passes `offSeen` from that same record, so the sentence is false.

**LOW: the same file's lines 12 and 35 are incomplete after the fix.**

- Line 12 says any new reading with a halted child and a held stop owes no line. `arbiterHoldsStop` now also requires batten to be running and the run not to be paused, cancelling or cancelled.
- The `## Tests` section does not name the two new `TestRunWatch` rows or `TestArbiterHoldsChildStop`.

Editing that file requires running `lym loom validate-description` afterwards.

No other twins disagree. The `doc.go` text of `dobbyengine` and `battenshed` and the changed doc comments match the code, and the grep of `docs/overview.md` showed no line about the hold.

I created no throwaway repository.

Tool calls:
1. A grep of `docs`, the summary and the sibling `doc.go` files for mentions of the run watch and the hold rule, since my context lacked those references.
2. A read of `_lym/landing/summary.md`, since my context had not shown it.
