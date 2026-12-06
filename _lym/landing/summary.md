# Name both errors when a farm runner fails to start in both namespaces

A farm server running as the unprivileged farm user failed its start probe on a farm machine with
`a runner's namespaces, mount steps or seccomp filter failed: fork/exec ...: operation not permitted`.
The machine allows unprivileged user namespaces, so the cause is not known.
`startInNamespaces` in `internal/farmserve/launch.go` starts a runner in a user namespace of its own first,
and on a refusal starts it again in the server's user namespace.
When both starts failed, it returned only the second error, which hid why the first start was refused.

This change does not fix the start failure; it makes the next one name its cause.
It could not be reproduced on the development host, so no test fails before this change.

## What changes

- When the fallback start fails too, `startInNamespaces` returns one error that names both starts' errors and wraps each,
  so `errors.Is` and the probe's message see both causes.
  The text reads `in a user namespace of its own: <err>; in the server's user namespace: <err>`.
- A first error that is not a user-namespace refusal is returned as before, with no second start.
- A start that succeeds, in either namespace, behaves as before.
- `internal/farmserve/doc.go` states that a start failing in both reports both errors.

## Tests

- `TestStartInNamespaces` covers the fallback's four outcomes through an `export_test.go` hook:
  a first start that works, a first failure that is not a refusal, a refusal followed by a working fallback,
  and a refusal followed by a failing fallback that names and wraps both errors.
- `lymbin.StartUnprivilegedFarm` starts a farm server or its start script as the test's own user,
  with no capability and no user namespace of its own, as a farm machine's farm user starts it.
  `StartFarm` and it now share one start routine.
- `TestStartProbes` gains `SeptimsSetupPassesForAServerWithNoCapability`, which runs the probe through it.
  It passes on the development host and stays as a guard.
- `PATTERN.md`, `pattern/PATTERN-test-isolation.md` and the `lymbin` package doc name the second start function
  as allowed beside `StartFarm`.

## To check by hand

- On the farm machine that failed, run `lymfarm --probe` as the farm user with this build.
  The failure that it prints now names both starts' errors; the start failure itself is still open.

## Merge danger

**Door:** two-way
**Blast radius:** farmserve
