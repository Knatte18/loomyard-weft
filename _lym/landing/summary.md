# Gate: timeout skips suspended time; targets narrow a marked key

Two fixes to `lym gate test`, in the tier run and in target selection.

## A tier's `timeout_min` counts only awake time

A tier the host hibernated through was killed on waking as past its `gate.tiers.<tier>.timeout_min`.
The report then sent the reader after a hang or a higher limit, and neither applied.
`withTimeoutMin` (`internal/gatecli/tierrun.go`) took the wall clock whenever it had run further than the monotonic one,
so time spent suspended was charged against the bound.

The bound now reads only the monotonic clock, at each poll of at most `timeoutMinPoll`.
On Linux that clock stands still through a suspend.
Some platforms' monotonic clock goes on counting through one,
so a poll whose reading ran more than `timeoutMinPoll` past the wait it asked for counts only that wait.
A tier that hangs while the host is awake still times out.
The build step's `gate.build.timeout_min` and the `--copies` shared prebuild use the same bound and change the same way.

Closes #295

## Explicit targets beside a marked key narrow its call

`lym gate test --gate upkeep <package> -- -run <test>` dropped the key's `marked` scope for the explicit targets.
It then ran the key's listed tier0 over the package,
so a tier1 test marked `//lym:only upkeep` skipped and the call exited 0.
A key of scope `marked` now keeps its scope beside explicit targets:
its guard step runs the marked tests in the packages the targets name, each under its file's tier.

- A target names a package by its path relative to the scanned module (`./x`, `.`),
  and one ending in `/...` names the packages below it too.
  An import path names none.
- Targets that name no package holding a test marked for the key refuse the call.
  For a test the key does not reach, the refusal names the call that holds no test back:
  `lym gate test --tier <its tier> <its package> -- -run '^<its name>$'`.
- A narrowed call names on stderr the tests it keeps, each target that names no package holding one,
  and a caller's `-run` it replaces.
- `--copies` beside a marked key is refused, since the guard step that runs its tests runs no copies.

Keys of other scopes keep the old rule: explicit targets replace the key's scope.

The darn writer's instruction for its single measuring call now also names the `--tier` call with no `--gate`,
for a test the measuring key does not run (`contracts/stencils/darn/darn-fragment-make-change-gated.md`).

Closes #298

## Design decisions

- The timeout leaves suspended time out instead of detecting a suspend and rerunning the tier,
  so work the suspend did not spoil is not repeated.
- A marked key with targets runs the marked tests instead of refusing:
  the call names both the package and the key.
- A caller's `-run` after `--` does not pick among the marked tests.
  The guard step appends its own `-run '^(<names>)$'`, which go test applies instead,
  so the caller's `-run` does not narrow the marked tests.
  The other words after `--` still apply, so a `-skip` that matches a marked test keeps it from running.
  A narrowed call names the replaced `-run` on stderr; a marked-key call with no targets replaces it without saying so.

## To check by hand

- No test suspends or hibernates a host: the suspend handling is pinned on a fake clock only (`TestWithTimeoutMin`).
- The pre-tier ceiling and go test's own `-timeout` do not use this bound.
  On a platform whose monotonic clock counts a suspend, they may still fire after one.
- `contracts/stencils/darn/darn-fragment-make-change-gated.md`: check that the added `--tier` call names no runner's filter flag,
  since the fragment also serves .NET, where a go test `-run` filter selects nothing.
  The call ends in `-- <the args by which its tier's runner selects that one test>`.
- `markedScope` (`internal/gatecli/only.go`): a narrowed marked call overrides a caller's `-run`
  and drops targets that name no marked package, and can exit 0 while the test the caller selected never ran.
  The stderr line reports both; the call is not refused.
- Target spellings of a narrowed marked call (`targetNamesDir`, `internal/gatecli/only.go`):
  check that the cases in `internal/gatecli/scopes_integration_test.go` cover the spellings you rely on.
  Absolute paths, parent-relative paths and wildcards in the middle of a pattern have no case there.

## Merge danger

**Door:** two-way
**Blast radius:** gate

`gate.tiers.<tier>.timeout_min` and `gate.build.timeout_min` now bound awake time instead of wall-clock time.
A hub's existing values stay valid in the same unit, no record or config file changes shape,
and reverting restores the old count.
