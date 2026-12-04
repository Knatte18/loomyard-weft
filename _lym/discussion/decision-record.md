## Goal

```markdown
## Seen

On 2026-12-04, two runs reached Finalize on `main` three seconds apart and verified one after the other instead of as one batch:

- `farm-skip-selftest-fallback` queued for the parent lock at 13:40:53.7.
- `farm-compiler-crash-as-failure` acquired it at 13:40:56.4 and started its finalize verify alone.
- The first run waited behind it as a waiter, for a verify of its own afterwards.

Earlier the same day, `intake-real-issue-filter` and `farm-compiler-crash-as-failure` each ran a separate finalize verify, side by side on Neve's two gate slots.
Each verify then started again from scratch when another landing moved `main` under it.
`landing.batch_max` is 10, so a batch had room for both.

Each finalize verify costs 6 to 9 minutes, so one missed batch roughly doubles a landing's wait.

## Idea

Find why the lock holder's batch did not take a run already queued at Finalize on the same parent, and why the waiter was queued before the holder yet got the lock after it.
A run that arrives at Finalize while another holds the lock and has not started its verify should join that batch.
A run that arrives after the verify has started waits for the next batch, and that batch takes every waiter at once.

## Done when

Two runs reaching Finalize on one parent within the holder's gather window land as one batch with one verify.
A test in the landing queue's package shows it.
```

## Scope

## Decisions

### Added after Discussion (parent, 2026-12-04): A judged fixer change may lead a batch

Decision: Take option (a): a run whose fixer change a gate pass already judged at the task head, its outcome cleared, may lead a batch and take queued waiters; a failing batch is bisected with that run as the first suspect. A run whose fixer change no gate pass has judged still neither leads nor lands in a batch.

Rationale: Landing speed is the operator's main worry; the incident cost one full finalize verify, 6 to 9 minutes, and bisection keeps a bad fixer change from landing with others.

## Constraints

## Auto-mode assumptions

## Open risks

## Acceptance criteria

## PATTERN changes

- `PATTERN-landing` — changes: A run whose Finalize entry holds a fixer change no gate pass has judged neither leads a batch nor lands in one; once a pass judged it, the run may lead a batch, and a failing batch is bisected with that run as first suspect. — added after Discussion (parent, 2026-12-04)
