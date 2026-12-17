## Goal

```markdown
## Problem

`internal/fabricengine` spends most of its gate time in three non-parallel tenter tests:
HostMerge (about 50 s), HostGitRequest (about 27 s) and HostGit (about 5 s), measured on Neve on 2026-12-17.
Every git call in a host step runs under its own tenter start,
so a host step with many git calls pays the confinement start once per call.
Pruning the tests cannot pass that floor; the serial chain alone holds the package near 60 s.

## Change

Make one host step reuse one tenter confinement for all its git calls,
instead of starting tenter once per call.
The confinement's policy and what it allows stay as they are.

## Acceptance

- One host step starts tenter once, whatever its number of git calls.
- `internal/fabricengine` runs within 30 s on Neve, measured with one foreground
  `lym gate test --host local --tier 2 ./internal/fabricengine` before and one after; no repeats.
- Existing host-merge and host-git tests keep passing; extend them rather than adding narrow new ones.
```

## Scope

## Decisions

### Added after Discussion (parent, 2026-12-17): One runner per host step, with leftovers ended after each git

Decision: Run every confined git of a host step through one long-lived sh runner under tenter with the same host git policy. After each git the runner sends SIGKILL to -1 when it is PID 2 in tenter's own PID namespace, so no process a git leaves behind outlives that git, as today. Without the namespaces layer behaviour is unchanged. A test shows a leftover process started by one confined git is gone before the next git runs. The two foreground fabricengine measurement calls, before and after, are allowed.

Rationale: The entry keeps the confinement's policy and what it allows as they are; ending leftovers after each git keeps today's per-git lifetime, which is the narrower reading, while still starting tenter once per step.

### Added after Discussion (parent, 2026-12-17): One more after measurement

Decision: Allow one more foreground call of lym gate test --host local --tier 2 ./internal/fabricengine on bad4b2fc0 or later as the after figure; the failing after run does not count. No further repeats.

Rationale: The approved after run failed on two bugs since fixed, so it gives no after figure from a passing run.

## Constraints

## Auto-mode assumptions

## Open risks

## Acceptance criteria
