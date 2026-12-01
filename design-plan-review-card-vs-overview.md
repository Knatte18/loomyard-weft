# Plan review passes cards that misstate a file's contents or conflict with overview decisions and PATTERN files

`plan-review-card-vs-overview` · Note · bug, loom, stencil, burler

## Seen

An approved plan held cards that stated something false about the code, or conflicted with a rule binding the same work.
No plan stage or card gate caught them; implementers follow the card, so the fault landed in the code (issues #329, #339).

- A card said a test file held only the rows moving elsewhere, so the file could go.
  The file also tested an unexported rendering helper that the new location cannot reach.
  Those rows were dropped with the file, and the helper's output format was left with no direct test: coverage was lost silently.
  (task `fabric-core-pull-replay`, note `06-replay-classification.md`)
- A card told the implementer to put asserting helpers in a testkit package.
  `PATTERN-test-isolation` says a kit asserts nothing beyond its own setup, and its named exceptions do not include that kit.
  The card was followed.
- A card's test removals conflicted with a decision in the plan overview that every engine branch fed by a core rule keeps a test.
  The implementer followed the card, and some branches were left with no test at the hub level.
- A card stated that a test row needed only a narrower setup, judged from what its effect check read.
  The row's other checks also covered what the narrower setup changed, so a check had to be loosened.
  (task `fabric-core-add-clone`, notes `03-fabric-test-imports.md`, `webster-master.md`)

## Idea

Plan review checks each card against the facts and rules that govern it:

- the overview decisions and the PATTERN files that govern the paths the card touches;
- what a file or test the card deletes, empties or narrows actually holds.

When a card deletes or empties a test file, plan writing lists every test in it with where each one goes,
and plan review or the card gate compares that list with the file.
