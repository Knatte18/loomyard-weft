# Code-review fix instructions cite per-test times that gate logs and remeasure report do not hold

`review-cites-missing-test-times` · Task · bug, burler, gate · running · Code-Burler-Review

Imported from [issue #408](https://github.com/Knatte18/loomyard/issues/408).

A burler fixing a round-1 code review was told, for finding F8, to use a per-test time for each own-hub case the change removed.
No gate log or remeasure report held such a time for most of those cases.
The agent could name a measured cause for one check only and deferred the rest in its report.

This is abnormal: the review instructions cite data the gate and remeasure outputs do not produce, so the fixer cannot follow them.
Either the gate log or the remeasure report should record per-test times, or the review finding should stop citing them.

Provenance: task ts-loomcli; note burler-code-r1.md.