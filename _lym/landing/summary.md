# Fold the hardencli tests into one sandbox flow over one hub

The `internal/hardencli` tests built more fixtures than their rules need.
The tenter confinement test copied its own hub, added its own pair and built its own sandbox hub,
and the refusal checks of the sandbox flow added a pair per refused worktree.
This change folds both tests into `TestSandboxVerbs`, one ordered flow over one hub, and changes no production code.

The package's test cost, before and after, measured on the same build host:

| | Before | After |
|---|---|---|
| Processes | 426 | 279 |
| Git calls | 425 | 278 |
| Top-level tests | 2 | 1 |

## What the flow does now

- On Linux the hardener worktree has `shuttle.tenting` on and a stub tenter first on PATH.
  The first `new` step's one deploy pins the confinement:
  inside the stub tenter where the kernel enforces tenter's grants, and outside it where tenting is n/a,
  while the stub refuses every start, so a deploy that reached tenter would fail.
  On a kernel that enforces tenter's grants, a step before it checks that `new` under a refusing tenter fails and deploys nothing.
  The test that held these rules built a separate hub, pair and sandbox hub for them.
- The refusal checks share one worktree that first holds no seed, then a darn seed, then a sandbox root as well,
  instead of three pairs with one state each.
- Every rule the removed test and subtests checked is a step of the flow.

## Design decisions

- The flow sets PATH with `t.Setenv`, so it no longer runs in parallel; the package holds no other test to run beside it.
- Tenting is set only on Linux, where tenter runs; elsewhere every deploy is expected outside tenter, as before.

## To check by hand

The farm host this was measured on does not enforce tenter's grants, so the step with a refusing tenter did not run there.
It runs on a Linux machine whose kernel enforces them.

## Merge danger

**Door:** two-way
**Blast radius:** tests
