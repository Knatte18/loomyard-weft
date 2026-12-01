# plan review: cards that conflict with overview decisions or PATTERN files pass

`plan-review-card-vs-overview` · Note · bug, loom, burler

Imported from [issue #339](https://github.com/Knatte18/loomyard/issues/339).

**What happened:** an approved plan held cards that conflicted with other rules binding the same work.

- One card told the implementer to put asserting helpers in a testkit package, while `PATTERN-test-isolation` says a kit asserts nothing beyond its own setup, and its named exceptions do not include that kit. The card was followed.
- One card's test removals conflicted with a decision in the plan overview that every engine branch fed by a core rule keeps a test. The implementer followed the card, and some branches were left with no test at the hub level.
- One card stated that a test row needed only a narrower setup, judged from what its effect check read. The row's other checks also covered what the narrower setup changed, so a check had to be loosened.

**Why it is abnormal:** implementers follow the card, so the conflict lands in the code and is left for review to find.

**What to do:** have plan review check each card against the overview decisions and the PATTERN files that govern the paths it touches.

Provenance: task `fabric-core-add-clone`, notes `03-fabric-test-imports.md`, `webster-master.md`.
