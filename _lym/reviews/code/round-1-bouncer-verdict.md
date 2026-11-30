---
verdict: CONTINUE
rationale: "Round 1 carries two BLOCKING findings (F1: no reproduction from a recorded KWin snapshot; F2: loose windows left outside zones) and one gating design MEDIUM (F3: root-cause account claims more than the evidence shows)"
---

The decision rule gives `CONTINUE` on any BLOCKING finding, and on a `design` finding at MEDIUM or worse.
F1, F2 and F3 meet it.
F4 is a `scope` MEDIUM and F5 to F7 are LOW or NIT, so none of them decides the verdict.

No finding is relabelled in class or severity, and no finding cites a `PATTERN` entry.

Focus departures: the one departure is ratified.
The fixed-caption claim depends on Konsole's runtime handling of the `tabtitle` profile property, which the reviewer could not drive in a KDE session.
Naming it unverified in F3 and F4, without ruling on it, is sound.
