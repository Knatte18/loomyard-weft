---
verdict: CONTINUE
rationale: "Round 1 carries four BLOCKING findings (F1 lease refusal ignores ReleaseDown, F2 install under lock re-checks only the signature, F3 container check cannot run on Neve, F4 new test package has no TestMain) and a design-class MEDIUM (F5); no finding relabelled."
---

## Why the loop continues

Each of the four BLOCKING findings is enough on its own to hold the loop open.
F5 is a gating-class (`design`) finding at MEDIUM, which holds it open too.
This is round 1, so no key recurs and no fix has been read by a fresh reviewer.

- F4 cites `PATTERN-test-isolation`, which `PATTERN.md` lists. It stays BLOCKING.
- F12 cites `pattern/PATTERN-cli-cobra.md:66`, a line in the list of naming deviations that the plan leaves incomplete.
  The finding claims a stale description, not a broken rule of `PATTERN-cli-cobra`, so it stays LOW.
- F3 is class `decision`: its fix is a choice for the parent or the operator, between running the container check outside the run and installing a container tool on Neve.

No finding's severity or class was relabelled.

## Focus departures

The review records one departure, on whether a full `lym` binary arrives without stalling gate traffic.

- Ratified for the farm's side of the transfer: how the farm sends chunks is left to the other task the review names.
- Rejected for the listener's side: the size of a built `lym` against the fetch bound can be measured and was not.
  It is carried into the round 2 focus.
