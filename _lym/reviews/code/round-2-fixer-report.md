---
dispositions:
  - id: F1
    disposition: fixed-differently
    reason: "Added the new commit with a Root-Cause trailer, but did not write that lym.test and the Go link process together pass 4096 MB: their kill-line figures sum to 3678-3714 MB. The trailer names them as about 3.7 GB of the 4168-4209 MB tree that passed the limit. It also drops the clause that the compile's memory does not follow the host's processor count, which only one emulated-count build supports; the commit body states that measurement instead."
---

## Changes

- F1: commit `08b36acaa`, `cmd/lym: fix F1 — record the measured root cause of the farm memory kill`, made with `--allow-empty`.
  Its body says nothing measured shows cf9a7794's claims, gives the measured build peaks and claims no memory bound.
  Its `Root-Cause:` trailer names `lym.test` (3032-3055 MB) and the Go link process (646-659 MB),
  with `dotnet` (176 MB) and `csc` (95-113 MB) as a small share.
  The figures match the three kill lines in the cited gate logs.
- No file changed, so no test was added or red-checked and no comment was linted.
  `lym gate test --guards` passed before the commit.

## Self-check

- fix-code-correctness: no findings.
- fix-code-consistency: no findings.
- fix-proposal: no findings.

## Disputed

None.

## Deferred

None.

## Rulings

None reached this round.
The arbiter's earlier ruling `arbiter-r1-4d1253` in the decision record words the trailer as the two processes being "what passes 4096 MB";
the commit departs from that wording for the reason given for F1.
Two lenses also noted that the decision record's "No test seam" entry still attributes the excess to the farm host's processor count and memory,
which this round does not write.
