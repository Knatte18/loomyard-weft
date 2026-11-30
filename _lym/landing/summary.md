# Research: what uses the CPU in test runs, and how to cut test time

Adds `docs/research/gate-cpu-study.md` and its line in `docs/research/README.md`.
No code or configuration changes.

The study follows `darn-slowdown-study.md`, which left open why verify passes slowed from W44 to W45,
why a test run alone got slower, and what uses the machine's CPU.

## Findings

- Test runs took 68 % of the busy CPU in a sampled five minutes, long-lived hub services 12 % and agent sessions 10 %.
- The W44 to W45 rise in the mean verify pass has several causes.
  Test results stopped being reused across two tiers when all tiers began to share one test binary (`6c5727df0`),
  a failed pass began to hold a fixer agent and a rerun (`a9536680b`),
  fewer passes reused a green run (`5abbc19f9`, the weakest of the three), and waiting outside the tests grew.
- A run costs more CPU mainly because no test result is cached since `89b5434fc`, and there are more tests and packages.
- The Go build cache is already shared across worktrees:
  a worktree with no earlier build compiled and vetted nothing.
- `-parallel=12` took a five-package tier1 run from 116 to 86 s at the mean, in two pairs of runs on a loaded machine.
  `-p=1` was slower and `-vet=off` showed no saving.

## Proposals

The report ranks seven changes by saving against work, led by more test parallelism per package,
cutting the slowest `internal/fabricengine` tests and restoring the tier0 test result cache.
None is applied here.

## Merge danger

**Door:** two-way
**Blast radius:** docs
