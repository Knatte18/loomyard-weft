```yaml
lens: leanness
outcome: reported
```

Task: leanness review of the decision record and support log, looking for content to move or cut.

- **LOW — Notes for the plan writer, first bullet:** it repeats D4. D4 already says the swap goes "through today's update path: wait for active runs, probe, keep the previous binary, restart". The note says the same and adds only the two file paths. Cut the bullet, or keep just the paths in `relevant.md`, which already lists both files.
- **LOW — Auto-mode assumptions:** all three bullets repeat decisions. The route is D4/D7, the farm pin written by `lym gate farm start` is D4, and the nanosecond serial is D1. The section is required, but each bullet could be a one-line pointer such as "route: D4, D7" instead of restating the content, which breaks say-it-once. The support log's question ledger already records these auto-picks.
- **LOW — Constraints, PATTERN bullets:** five of them only say the design complies (`PATTERN-lym-files`, `-cli-cobra`, `-child-processes`, `-tolerant-records`, `-test-stand-ins`/`-test-isolation`). They state no requirement the plan writer would otherwise miss. The test-isolation bullet also repeats the first acceptance criterion's use of `farm_linux.go`. Keep only the bullets that bind a choice: `PATTERN-gate-farm` (release only over `farmwire`), and `PATTERN-lym-files` because new files and the lock must be named in `lymdirs`. Drop the rest.
- **LOW — Scope "Out", dev builds:** this repeats D5's bound ("a Neve hub running a dev build has no verified release…"). Keep one of the two. Scope is the better home, with D5 pointing to it.
- **LOW — Goal, third paragraph:** it summarises the whole design (sign, carry, check pin, no swap), and the Decisions say all of it again. Under the bug-entry rule, Goal needs the fault and how to reproduce it. A single clause naming the aim would do.
- **LOW — Open risks, OSL46 platform:** D6 already covers this ("A release whose platform differs… refused"), so the line names no risk the parent must settle. Either cut it, or say what is actually open: OSL46 may not be x86_64 Linux, in which case Neve's release never reaches it.
- **Keep, no finding — D2 evidence paragraph:** it is long, but the rubric's unpinned-tool-fact rule requires the recorded command and its output, so it passes the completeness-before-leanness test and stays.
- **Keep, no finding — D6 install steps:** they read like plan detail, but probing before the rename, the rename order and the machine-wide lock are safety requirements the plan writer must keep. They stay in the decision record.

Emphasis, outside my lens:
- **D5:** "the down reason names … which side lacks a verified release" reads as a wording requirement, but no acceptance criterion pins it. It is a plain behaviour that a broad test could assert.
- **D6 and D1 together:** D6 makes a receiver write the release into its release directory. Under D4 that receiver can then push to a farm, so every receiver becomes a carrier. The record implies this but never states it.

Further tool calls: none. My context held everything this lens needed.
