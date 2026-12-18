## Goal

````markdown
Imported from [issue #507](https://github.com/Knatte18/loomyard/issues/507).

## What happened

A fixer agent's friction note reports that the whole-diff gate failed once on a test in a package the branch did not change, and passed on later runs:

```
`TestStartCapture/an_unreadable_wait_record_keeps_a_queued_child_queued` in `internal/driftengine` failed once and passed on the later runs,
in a package the branch does not change, so it looks intermittent.
```

## Why it is abnormal

A test that fails once and then passes in an untouched package is flaky.
It can fail a gate for a change that did not cause it and send a run into a fix round for nothing.

## What to do

Find the source of the intermittent failure in `TestStartCapture/an_unreadable_wait_record_keeps_a_queued_child_queued` (timing, shared state, or a file permission setup) and make the test deterministic.

Provenance: skills-only-load-sources/burler-code-r1.md
````

## Scope

## Decisions

### Added after Discussion (parent, 2026-12-18): No test seam: the flake is a race in the test, fixed in the test alone

Decision: The fix moves TestStartCapture's wait-record changes from a goroutine into the synchronous read callback; production code is unchanged, so the changed test passes on the merge base and the red-first check does not apply.

Rationale: The flake was the test's own goroutine running late past maxQueueReadFailures; a test-only fix has no production bug for a red-first test to show.

## Constraints

## Auto-mode assumptions

## Open risks

## Acceptance criteria
