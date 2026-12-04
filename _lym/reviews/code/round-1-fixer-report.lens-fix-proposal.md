```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the reviewer's F1 and F2 proposals, both applied as proposed, in `_lym/landing/summary.md`.

**[LOW] The F1 bullet applies one up-to-date-tree condition to both local runs, but the review evidence shows it for one**
- Changed text: `## Design decisions`: "On Neve, with restore already up to date and the build outputs present, the whole local run takes 9 to 11 s".
- The review's evidence (round-1-review.md, "Figures checked") records `All projects are up-to-date for restore.` only for the 9.09 s run, `20261204T083705Z`.
- The 11.39 s run, `20261204T083812Z`, was a rerun opened by the gate's resource-shortage rerun line. The review shows nothing about its restore state or its build outputs.
- The "9 to 11 s" range uses both runs, and 11.39 s rounds to 11. The stated condition therefore covers a figure the record does not support.
- This is a minor overstatement of the kind the original F1 finding targeted. It would be removed by writing "9 to 11 s on Neve, the faster run on an up-to-date tree" or by quoting only the 9.1 s run's condition.

No other finding.
- F2's new sentence, "which package or file it found missing is not known", is consistent with the unchanged sentence "a restore that needs a package absent from the sent set cannot complete". That sentence is conditional and does not assert the cause.
- F2's "reference no package" matches the reviewer's reading of the `src/` csproj files. The table's "13 packages sent" matches "the 13 sent".
- The unchanged first design bullet, "that fix's own proof run on the farm gives the .NET farm time", agrees with the F1 replacement text.

Throwaway repositories created: none.

Further tool calls: none, since the context held everything this lens needed.
