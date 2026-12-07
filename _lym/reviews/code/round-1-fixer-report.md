---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed-differently
    reason: "The proposed 'p99s of 175 to 216 ms at load 42 to 50' misstates the load; run4.log and run5.log put 216 ms at load 42.34 and 175 ms at load 43.08, so the report gives 216 and 175 ms at load 42 and 43."
  - id: F3
    disposition: fixed
  - id: F4
    disposition: fixed
  - id: F5
    disposition: fixed-differently
    reason: "The proposal renamed the count of 59 scopes to 59 children, which was never counted, and named only other tabs as sharing the Konsole scope, which also holds a main.scope. The report keeps '59 scopes' and says 'that Konsole's other child scopes, such as any other tab'."
  - id: F6
    disposition: fixed-differently
    reason: "The proposed 'every case but plain tmux's first case each call' is false: one reed_no_jobs_1 measurement echoed 1074 bytes, and the 1071 comes once per repeat, not per call. The report and the change description state both."
---

## What changed

All changes are in `docs/research/reed/typing-lag/report.md` (commits `0cdfe1898`, `b2eb550ef`) and `_lym/landing/summary.md`.

- F1: the 7 MB/s, 125 MB and read calls are named as the server's read counters, reaped children included; pane output is given as about 4.1 MB/s.
- F2: the Verdict says what was measured and what is inferred, and adds the plain server's long tails under load.
- F3: the busy cases' rate and the repeat counts are corrected in the change description.
- F4: added the sentence on what `reed_mouse_off` measures, worded "in any case that ran" because the test has a motion case that did not run. The optional logging was not added.
- F5: the CPU share is credited to the Konsole scope.
- F6: the echo byte counts are stated with their exceptions.

No test was added or changed, so no red check applies. `lym loom validate-description` and `lym loom lint-comments` pass.

## Self-check

- fix-code-correctness: no findings.
- fix-consistency 1, MEDIUM (plain tmux in another tab contradicts the new share text): fixed.
- fix-consistency 2, LOW (Verdict and summary compare weights across levels): fixed.
- fix-consistency 3, LOW (paint bullet says the bytes are the same): fixed.
- fix-consistency, note outside the change set, no severity (Results joins the worst plain median and p99 into one measurement): fixed.
- fix-proposal 1, MEDIUM (a reed measurement echoed 1074 bytes): fixed.
- fix-proposal 2, LOW (59 children against 59 scopes): fixed.
- fix-proposal 3, LOW (Konsole's `main.scope` also shares): fixed.
- fix-affected-set 1, LOW (first case of each repeat, not call): fixed.
- fix-affected-set 2, LOW (paint bullet): fixed.
- fix-affected-set 3, LOW (plain tmux in another tab): fixed.
- fix-affected-set 4, LOW (weight comparison in Verdict and summary): fixed.
- fix-affected-set 5, LOW (summary states the busy rate twice): fixed.

## Disputed

None.

## Deferred

None.

## Rulings

None.
