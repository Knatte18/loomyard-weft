# Landing gate does not rerun a leaked-process package failure, so a flaky leak halts Finalize

`landing-rerun-leaked-process` · Note · bug, landing, gate

Imported from [issue #370](https://github.com/Knatte18/loomyard/issues/370).

## What happened

A Finalize landing gate ran 39918 tests with none failed and exited 1 on one package-level failure:
a `tmuxkit: process <pid> left running by the package` line for `internal/beamcli`, reported as `failed outside any test`.
The landing gate did not run it once more on the same head, as it does for failed tests.
The fixer attempts were already spent, so the run halted at once:

```
landingshed: producer stuck producer=Finalize reason="landing stop: the fixer spent every attempt of Finalize and the landing gate still fails; ..."
```

## Why it is abnormal

A leaked-process failure depends on timing, like a test that fails on a race.
The same-head rerun excludes every package that failed outside any test, on the ground that a rerun repeats it, which holds for a build error and not for a leaked process.
A flaky leak therefore costs a fixer attempt, or halts the run for a human when none is left.

## What to do

Let the landing gate rerun a failure whose only package-level cause is a leaked process, running that package once more, and record it as flaky when the rerun passes.
Build, vet and lint failures keep their present handling.

Provenance: task `status-line-row-kind`, note `loom-halt.md`.
