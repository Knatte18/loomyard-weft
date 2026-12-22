# Support log: a proper test cut of the landing, fabric and git packages

## Interview

No operator and no advisors took part.
Every question was settled by the writer from the board entry, the code and git history.

**Turn 1: what the good cuts did differently.**
The three commits the entry names were compared with `77ef2fb2f` by `git show --numstat` and their messages.
The entry's figures hold.
The difference is the standard for deletion and the amount of extraction: 3, 32 and 56 new production functions against 123.

**Turn 2: where each package stands.**
Seven read-only surveys covered the comparison and the test files of the six packages.
`internal/landingshed`'s tests are nearly all tier0 over fakes; only four tests use git.
`internal/fabriccore`'s are tables already.
`internal/fabricengine` was cut before.
`internal/gitrepo` builds about 260 repositories, counted by hand from builder calls.

**Turn 3: can a real gate be added to the landing flow without more git calls?**
Measured with `lym gate test ./internal/landingshed --tier 1 --no-carry -- -run <test>`, reading the cost line of each log:

| Test | Git calls |
|---|---|
| `TestFinalize_RemovesIgnoredLeftoversOfADeletedDirectory` | 654 |
| `TestFinalize_OverRealHub` | 467 |
| `TestVerifyGate_RealVerifytreeScenario` with `TestFinalize_NarrowsTheGateToTheDiff` | 24 |

The first two each build the shared hub template, so their sum exceeds the package's 1,073.
Folding the leftovers test into the flow's hub leaves room for the new steps.

**Turn 4: is the rebase push dead?**
A search for callers of `Push` and `PushCoalesced` in `internal`, `cmd` and `tools` finds none in production.
The matching calls belong to other types: the Bolt, batten's and the pusher's own function fields.
The dead-code guard has not named them; its analysis keeps exported methods of types that reach reflection, which may be why.

**Turn 5: which rules are worth moving?**
Each survey was asked for rules with several outcomes whose move removes more test lines than it adds production lines.
One came back, the key filter of the config notice.

**Turn 6: lens review.** All six forks returned a report.

- interactions, existing-paths, bound-breaker, walkthrough: `spawnPairPush` cannot go. Fixed: D9 keeps it and says why.
- interactions, bound-breaker: parts said to run at the same time share fixtures and files.
  Fixed: G1, C1 and L1 move shared fixtures; G3 follows G2, and L3 and L4 follow L2.
- interactions: the order of queue upkeep loses its check. Fixed: D9 states the loss and why no landing is lost.
- interactions: one landed pair cannot show both record outcomes. Fixed: D4 writes each under its own slug.
- interactions: `pushSleep` has no clear part. Fixed: G1.
- interactions: two parts may write the shared walk helper. Fixed: C1.
- existing-paths, walkthrough: a plainly failing gate takes another halt. Fixed: D3 step 1 prints a failed tier summary.
- existing-paths: the stand-in study's entry is not named. Fixed: a constraint.
- existing-paths: the host-wait lock test's fate is unstated. Fixed: D8 keeps it.
- existing-paths: trimming `TestReadRun` may falsify a pattern. Fixed: D4 and the constraint on named tests.
- existing-paths: a guard list names a test file. Fixed: the last acceptance criterion covers files.
- bound-breaker: a seeded attempt record must match its entry. Fixed: D3 step 1 leaves the cap at zero, so none is seeded.
- bound-breaker: D2's bound is too strong. Fixed.
- bound-breaker: figures per package touched would cover one-line edits. Fixed: per package cut.
- bound-breaker: tier2 calls could rise. Fixed: D12 holds every row a part states.
- walkthrough: a lone run whose parent moved gates once, not twice. Fixed: D3 step 3 and its criterion.
- walkthrough: some deletions belong to no part. Fixed: D11's contents.
- walkthrough: `Push` is a fixture of kept tests. Fixed: D9 and G1.
- walkthrough: steps 4 and 5 need the upstream set and the directory committed first. Fixed: D3.
- board-scope: a peer's heap test would be deleted. Fixed: D2 keeps it.
- board-scope: the kept `internal/fabriccore` tests are not named. Fixed: D7.
- board-scope: who promotes the Sketch. Fixed: D11.
- leanness: cheap tables sit among the critical ones. Fixed: D3.
- leanness: the approval criterion cannot be checked in a change. Fixed: D11 holds the approval, the criterion is gone.
- leanness: a reverted first part leaves its later parts open. Fixed: D12.
- leanness: not every stop of `syncParent` is held. Fixed: D3 keeps two rows.
- leanness: repeats in D1, D3, D8, D10, the assumptions, constraints, notes and D7's table. Fixed: cut or shortened.
- leanness: the placeholder in this turn and the long lines. Fixed.

The writer's own check while fixing also kept `TestHibernateEndedPhases_AreTheEnginesTerminalPhases`,
which an entry in `cmd/lym/testonlycode_linux_test.go` gives as its reason,
and moved D10's function out of the file whose length may only shrink.

## Rejected alternatives

- **Take the first try and only delete the old tests.**
  It keeps the loops and about 100 facts and answer types the operator rejected.
- **Put the real-gate steps in `internal/loomcli`,** whose flows already run a real gate.
  `PATTERN-loom-core` has landing rules tested in the landing package, and it would raise git calls outside this task's packages.
- **A new flow test per package beside the old ones.**
  That is how the first try grew; extending an existing flow keeps its hub and rig.
- **Move destination choice in `internal/gitrepo`, the anchor refusals, the claim write choice or the PR-Review verdict into pure functions.**
  Each is reads with a stop after each, or is small enough that a flow row on a shared clone covers it.
- **Leave `internal/fabriccore` untouched, since it makes no git calls.**
  It is the second-largest body of tests here, and repeated snapshots and wording make up much of it.
- **Cut `internal/fabricengine` too.** Its flows are what the other deletions rest on.
- **A percentage goal per package.** The entry rules it out.
- **A builder-call cap per package.** The gate's cost baseline already holds each package to its git calls.
- **One arras task per package.** The operator prefers darn parts, and the kept lists settle the design per test.
- **Delete every tier0 rule table that guards none of the four risks.**
  `PATTERN-fabric-core` has rules tested in the core, so a rule nothing else reaches keeps one table.

## Review rounds

**Round 1.** The review approved the record with eleven findings, none blocking.
All are fixed in the record.
Tier1 coverage of `internal/fabriccore` was measured again for D7, over `internal/fabricengine`, the tests D5 keeps
and the tests over real git that D4 keeps.
It moved `CodeTipFromTransition` to the kept tables, which the review had not proposed.
D5 keeps the reconcile refusal beside the checkout one, against the review's proposal,
since the two verbs refuse an unreachable origin in different code.

## Question ledger

All picks are auto-picks by the writer.

- **What counts as critical?** The entry's four risks, and nothing else.
- **Is `internal/fabricengine` cut?** No; it is left untouched, with the reason in D6.
- **Which flow carries the landing gate?** `TestFinalize_OverRealHub`, paid for by folding in the leftovers test.
- **Is a wording assertion ever kept?** Only where the text tells the operator to discard or force something.
- **Do existing fakes under kept tests stay?** Yes; none is added.
- **May teardown assertions move from tier1 to tier2?** Yes, onto hubs the tier2 flows already build.
- **Is dead push code removed in this task?** Yes; it carries a large share of the push tests.
- **How are the parts sized?** Fifteen darn parts, one package each.
- **When may building start?** After the operator approves, after `tent-out-5-rest`, and for some parts after named landing and heap tasks.
- **Open, for the operator's review:** whether the deletions with nothing in their place are acceptable as listed in D3 to D8.
