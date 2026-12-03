## Goal

```markdown
## Seen (2026-12-03)

### A flaky farmserve test

The landing gate of `fabric-branch-and-handle` failed on the `internal/farmserve` tier2 test
`TestACallerWhoseUpdateTheFarmCannotPutInPlaceIsClosedWhenTheRefusalLifts`; a second run of the same head passed.
An earlier landing failed on the same test, after `farm-language-seam` landed its robustness fixes.

### Slow gatecli farm flows

`broad-tests-gatecli` (`65dc89da1`) cut the gatecli tests, but its timed runs showed no gain:
median 71.9 s before and 81.5 s after, the after runs at load 29 to 51.
The slowest tests are farm flows that wait out durations inside the farm listener and server subprocesses,
and no test seam reaches those durations.

## Fix

- Find what the farmserve test waits on that load can outrun, and make the wait follow the event it needs, not a time.
- Make the farm listener's and server's waits settable from a test, through a flag or environment value the subprocess reads,
  so the gatecli farm flows run with short waits.
- Time the gatecli package before and after (three runs each), then lower or drop gatecli's `package_budget_exempt` row
  to match, or name why it stays.
```

## Scope

## Decisions

### Added after Discussion (parent, 2026-12-03): Leave for the gatecli timings

Decision: The writer may run lym gate test --host local --tier 1 --no-carry ./internal/gatecli -- -count=1 three times on the base before any edit and three times on the finished branch, one at a time, plus at most one rerun of a call that fails for a reason outside the task. The change description gives each run's time and load average and the medians; the orch sets gatecli's package_budget_exempt row from them after landing.

Rationale: The entry asks for before and after timings; package_budget_exempt is a hub-file guard key only the orch edits from the prime.

## Constraints

## Auto-mode assumptions

## Open risks

## Acceptance criteria
