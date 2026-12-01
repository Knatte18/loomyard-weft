# Plan review checks cards; a re-deferred finding escalates

## What changes

**A carried finding the fixer defers again escalates.**
The Bouncer now escalates a round with cause `stalemate` when its fixer deferred a MEDIUM or BLOCKING finding that carries a finding of the round before, and that earlier finding was deferred too.
Before, such a finding, one needing a ruling or work outside the fixer's write surface, was deferred round after round until the bounce budget ran out, each round costing a review and a fix that changed nothing.
The escalation brief's detail names each finding, its summary and the fixer's reason.
The check runs below the soft-cap window only, for a round with no escalation record yet;
inside the window the budget and soft-cap rules settle the round as before.
A replay re-reads the recorded `stalemate` escalation, as the existing stalemate check does.

The escalation brief, the arbiter stencil, the orch role and `docs/overview.md` describe the new trigger.
The arbiter and the orch record the decision a deferral reason asks for before a continue, since a bare continue defers the finding once more.
The fixer step now asks that a deferral reason name what would close the finding, written for a reader who sees nothing else.

**Plan review checks cards against the facts and rules that govern them.**
The Plan-Review rubric adds these checks:

- what a card deletes, empties or narrows, read whole;
- a deleted or emptied test file's test list, compared with the file;
- a narrowed setup, read against every check of the test;
- each card against the overview's decisions;
- each card against the PATTERN entries governing the paths it touches, whether or not the plan names them.

The plan-cards block has the writer list every test of a deleted or emptied test file with where it goes,
and state that a narrowed setup keeps every check of the test.

**An aggregate goal is checked at plan time.**
The plan writer checks an aggregate goal, such as a net cut of test lines, against the tests the cards keep, and states in `## Shared Decisions` how the cards reach it.
Plan review flags a goal no card carries, and raises one the kept tests make unreachable as a `decision` finding.
The review-file format requires a finding on an aggregate to name its bar, the count it starts from and the verified candidates.
When those candidates fall short of the bar, the finding is a `decision` naming the reachable figure.

**A hub-wide config write goes to the hub orch or the operator.**
The discussion writer, its review rubric, the plan writer, the plan review rubric and the review-file format each state that a task session's write to a hub-wide config module is refused.
A step that needs one names the hub orch or the operator, working from the prime worktree, as the one who applies it, and a review raises it as a `decision` finding.

**A ruling that recasts the artifact goes back to the writing step.**
The fixer's parent ruling rule gains a third case.
A ruling whose change redesigns parts beyond the ruled finding's site, such as several plan cards, is left undone.
The fixer tells its parent once, with no reply awaited, naming the parts and asking for the run to go back to the step that writes the artifact.

## Design decisions

- **The re-deferral reuses cause `stalemate`** rather than adding a sixth cause.
  The arbiter, the orch route, the `circling` verbs and the escalation record already handle it, and the brief's detail tells the two triggers apart.
- **Only MEDIUM and BLOCKING findings count**, the severities that hold a round open; a LOW finding deferred twice does not escalate.
- **The test-list comparison is a review check, not a mechanical one.**
  Plan review compares a deleted test file's list with the file; no card gate parses the list.
- **The fixer asks for the writing step rather than taking it.**
  It cannot move the run, so it hands back the recasting ruling and its parent decides whether to send the run back.

## Tests

`TestBouncer_CarriedFindingDeferredAgain` in `internal/shedadapters/bouncer_stalemate_test.go` covers:

- a MEDIUM carried finding deferred in both rounds escalating with the fixer's reason in the brief;
- no escalation when the earlier finding was fixed, the finding is new, or it is LOW;
- the soft-cap rule settling a round inside the window.

The escalating row fails on the base, where the round returns Stuck.

## Merge danger

**Door:** two-way
**Blast radius:** review
