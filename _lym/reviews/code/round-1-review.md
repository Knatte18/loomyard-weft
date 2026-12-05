---
verdict: APPROVED
findings:
  - id: F1
    severity: NIT
    class: design
    origin: lens:code-correctness
    location: internal/testkit/tmuxrec/scenarios_test.go:157
    summary: the exhausted-poll failure text says no reading found the strand dead, though it now also fires when the status read it dead and the listing never did
    fix: "In internal/testkit/tmuxrec/scenarios_test.go:157, change the Fatalf text to \"no reading found the strand dead in both the listing and the status in paneEndPolls = %d reads; last = %+v\", keeping the same arguments."
---

### [NIT] Exhausted-poll message no longer names what was missing

**Location:** `internal/testkit/tmuxrec/scenarios_test.go:157`
**Issue:** The poll at line 150 now waits until both the listing and reed's status read the strand dead.
When it runs out because the listing kept reading the strand live while the status read it dead, the failure still says "no reading found the strand dead", which misstates that case.
The printed `last` shows both values, so the defect is wording only.

## Holistic review

The diff is the one condition and comment the parent's `No test seam` entry names, and it makes the change the board entry asks for.

- Focus 1: `reading` lists panes (`scenarios_test.go:32`) before `Status()` (`:38`), and a killed pane stays dead, so the new condition stops only on a reading taken wholly after the end.
  `started` and `stopped` follow a successful `StartSession` and a synchronous `StopStrand`, with no pane end in flight, so neither can straddle one.
- Focus 2: a failed `reading` leaves `Strands` or `Listed` empty, the `len == 1` checks fail, the loop keeps polling, and the final `Fatalf` prints `last` with its `Err`.
- Focus 3: the `Root-Cause:` trailer of 542f3932d names the defect the condition removes, and the commit message gives the listing-then-status order the code has.
- Focus 4: the added comment states why the condition checks both reads and follows the surrounding comment style.

The stored `session-ends.json` `ended` reading holds both reads dead, and `Replay.answer` answers reads in recorded order, so the replay makes the same calls as before.
`_lym/landing/summary.md` matches the diff; its `two-way` door and `tmuxrec` blast radius hold for a test-only change.

## Rejected

None.
