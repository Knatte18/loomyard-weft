# Research: halts per landed run after the stop fixes

The count of 131 unwanted halts in `docs/research/autonomy/stop-classes-2026-11-27.md` predates several fixes,
and was read as the current state.
`docs/research/stop-classes-remeasure.md` repeats it on the 40 newest runs landed from 12-01 on,
by the same classes, against the runs landed in the earlier window.
`docs/research/README.md` gets its entry.

## Results

| | 11-13 to 11-27 | 40 newest runs from 12-01 |
|---|---|---|
| Halts per landed run | 0.38 (115 / 301) | 0.45 (18 / 40) |
| Review escalations per landed run | 0.17 (50 / 301) | 0.35 (14 / 40) |
| Other halts per landed run | 0.22 (65 / 301) | 0.10 (4 / 40) |
| Driver stops with no halted state | 46 | 0 |
| Median hold of an escalation | 92 s | 62 s |

- Escalations of cause `decision` and `budget` have fixes and did not fall.
- Several classes with fixes show none in the new window,
  but most were too rare before for a zero in 40 runs to show they are gone.
- Many of those fixes change who settles a halt, so they cannot lower the count of halted states.
- The arbiter judged 13 escalations and settled 1.
  In 4 cases the verb it chose was refused with "no arbiter attempt holds the stop".
  The cause is not traced.

## Design decisions

- The headline counts halted states of landed runs, so the earlier window is recounted the same way
  rather than quoting its total of 131, which includes runs that never landed.
  The method reproduces that total and its count in every halted class.
- Of the runs landed from 12-01, the newest 40 are read, as the ones nearest the current build.
- Stops the earlier study saw only in notices and the orch's transcripts are not recounted;
  the report lists them as not measured.

## To check by hand

- The new window spans 16 hours; a rare class's zero in it is weak evidence.
- Fixes are matched to classes by their commit messages.

## Merge danger

**Door:** two-way
**Blast radius:** docs
