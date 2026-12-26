# Measure three, four and six landing gates at once on Septim

Septim's farm offers six run slots, but **it holds three whole landing gates at once, not six**.
The report `docs/research/farm-new-cpu-gate-times.md` now says so, with the figures and what limits the number.
Only that report and its entry in `docs/research/README.md` change; no code or configuration does.

| Gates at once | `tier2` wall time | Peak WSL memory, of 32,093 MB | Result |
|---|---|---|---|
| 3, two rounds | 121 to 124 s | 23,001 and 24,572 MB | all six passed |
| 4, one round | no valid time | 29,487 MB | all four lost their verdict |
| 6, one round | no valid time | 31,834 MB | five lost their verdict, one failed a test |

- **The first limit is the farm's RAM root**, 16,384 MB, which holds the runs' files.
  It filled up in the rounds of four and six, and the farm then takes away the verdict of every run that is going.
- **The second is WSL's memory.**
  It peaked 259 MB under its end with six, so a larger RAM root alone makes no room for them.
- **More than six slots are not worth trying.**
  Six gates would need an estimated 40,000 to 45,000 MB, and three already keep the CPU full for about 80 of their 122 s.
- **Four gates alone are not measured.**
  A `tier1` run of another task shared the RAM root for most of that round.
  By the report's estimate four are at the edge of both limits.
- **Two runs of other tasks** lost their verdict to the same lack of space and ran again on Neve.

The farm's own reserves are lower than what a whole gate takes:
2,048 MB for a slot's programs against 3,000 to 3,600, and 1,024 MB of the RAM root per run against 1,800 to 2,100.

## Design decisions

- The figures are added to the existing report, whose opening and next steps now start from them.
- One round of four replaces a second round of six.
  The first round of six failed for lack of space, so a second would have cost other tasks' runs again and shown nothing new.
- The report gives no time for the rounds of four and six.
  Each gate that lost its verdict ran `tier2` again by itself and passed, but no longer beside all the others.
- The times are not compared with the pairs measured the day before:
  the same tests on the same commit now take about a quarter more CPU time, for a reason not known.
- How to make room for more gates is left open, and the study stays `open`.

## Not run

`TestResearchPreamble_ListedReportsOpenWithThePreamble` in `cmd/lym`, which checks the report's preamble and its index entry, was not run by hand.

## Merge danger

**Door:** two-way
**Blast radius:** docs
