# Design a proper test cut of the landing, fabric and git packages

`landing-fabric-cut-redo` · Task · sketch, testkit, landing, fabric, git · starting · Worktree-Create

Decision record: [Sketch](decision-landing-fabric-cut-redo.md)

## Goal

Decide how the tests of the landing, fabric, teardown and git packages are cut properly, with production code that stays as simple as it is or gets simpler.

Operator decision (2026-12-22): the first try, `test-cut-landing-fabric` (commit `77ef2fb2f`), was reverted, and this task designs its replacement.
The operator goes through the Sketch before anything is built from it.
The Sketch therefore waits for the operator's approval: it is not promoted before that, and its record says so.

## Packages

`internal/landingshed`, `internal/pairteardown`, `internal/fabriccli`, `internal/fabricengine`, `internal/fabriccore` and `internal/gitrepo`.

`tent-out-1-exits`, `tent-out-4-sessions` and `tent-out-5-rest` remove the tenter code from these packages.
Treat that code and its tests as gone, and let the building wait until those tasks have landed.

## What went wrong the first time

- It added about 6,100 net production lines and 3,600 net test lines.
- It moved almost every small choice out, plain "read, check, go on" steps included, into about 100 new facts and answer types.
- It turned straight code into loops: the core names the next read, the caller reads, fills a struct and asks again. `syncParent` in `internal/landingshed/finalize_dirtyparent.go` at that commit is the clearest case.
- It deleted a narrow test only when a row or flow held everything the test asserted, call order and log lines included, so nearly all of them stayed beside the new ones.
- Its own figures show tier1 git calls going up, not down.

## What went well elsewhere

Compare with the tasks of the same project that cut much and added little, and take their method where it fits:

- `04c5428c0`, loom and plan: 9,809 net test lines fewer, 166 net production lines more.
- `1c56e8f40`, the shed packages: 12,467 fewer, 1,336 more.
- `302bda682`, webster: 9,098 fewer, 2,089 more.

Say what those did that the first try here did not.

## Constraints on the design

- No loop where a pure function names the next read. Code that reads, checks and stops stays straight code.
- A rule moves into a pure function only when it has several real outcomes that a table tests better than a flow.
- A few broad tests over real git, not many narrow ones. No recorded or imitated behaviour in place of the real thing.
- The narrow tests go in the same step that brings the broad test replacing them.
- Name the narrow tests that must stay because they alone guard against lost work, a landing without its gate, a push to the wrong place or the removal of a pair in use. Every other narrow test may go, even when an assertion about call order, wording or a log line goes with it.
- Each package ends with fewer test lines and no more git calls than before. A package where that cannot be reached is left untouched, with the reason. Set no percentage goal.
- A net rise in a package's production lines needs its reason in the record.

## What the record must hold

- Per package: today's production lines, test lines and tier1 git calls; what is cut, what is kept and why; the broad tests that replace it; the rules that move, listed by name, with their outcomes; the expected direction of each figure.
- The parts to build it in, each small enough for one `darn` task where that is possible. The operator prefers darn parts over arras parts. Name any part that needs a plan of its own, with the reason.
- The order of the parts, and which can run at the same time.
- One example, before and after, of a rule that moves and one of code that stays as it is, so the operator can judge the style.

## Reading `77ef2fb2f`

Use it as a reference for which rules exist and which narrow tests hold them: `docs/benchmarks/test-cut-landing-fabric.md` at that commit lists each kept test with its reason.
Take no code from it as given.

## Approved, with one more wait

Operator decision (2026-12-23): the Sketch is approved and may be split now.
This replaces the statements above and in the record that it waits for the operator's approval.

Every first part of a package also waits for `test-cut-fault-study`, beside the waits D11 gives.
That study puts small faults into the packages cut earlier and judges whether the standard in D2 is safe.
If its verdict asks for a change to D2, the parts are changed before they are released.

The operator approves the split itself before it is filed.
