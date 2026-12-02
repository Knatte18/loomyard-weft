```yaml
lens: fix-code-correctness
outcome: reported
```

Lens fix-code-correctness: I traced the changed code and tests step by step and found two issues. I made no further tool calls and created no throwaway repositories.

1. **MEDIUM** — `internal/farmserve/update.go`, the `probe` branch `case err == nil:` for a probe that prints another handshake version.
   - Its way forward says "paste a fresh `lym gate farm pair` command on the farm machine".
   - The refusal is recorded with `changeUpdateRecord` as `Refused`, and F4 removed `forgetRefusedUpdate`. Nothing a start or a handed pairing does now clears it.
   - Pasting the pair command from the same `lym` build leaves the farm refused, so the step cannot work. The farm only takes the build again once the caller's build changes.
   - The other recorded refusals were reworded to `refusedWayForward`; this one was missed.
   - Evidence: the `case err == nil:` return in `probe`, which still carries the old text, against `swap`'s `changeUpdateRecord(... record.Refused ...)`.

2. **LOW** — `internal/farmserve/update_integration_linux_test.go`, row `AProbeThatPrintsAnotherHandshakeVersion` with script `echo 2`.
   - The literal `2` only mismatches while `farmwire.HandshakeVersion` is not 2.
   - A bump of the handshake version would make that probe pass, and the row would then fail for the wrong reason.
   - It should print a value derived from `farmwire.HandshakeVersion`, such as `HandshakeVersion+1`.

I checked these and found them correct:
- `enterProvision` and `provision`:
  - The wait loop is correct on release, on a second hold and on ctx end.
  - A waiting provision is not counted, so `holdProvisions` and a waiting provision cannot deadlock.
  - ctx ends with the server on a successful swap, so waiters get the restarting refusal.
  - `RemoveAll("")` is a no-op when `staging` is empty.
- `swap`, with `RunnerBinary` as `installed`, as `previous`, or as another path, and with symlinked install directories:
  - It restores `previous` only when it moved `own`.
  - `restorePrevious` still finds `previous` after a swapped start put in place from the previous binary.
- `reapReplacedImageChildren` runs after the lock is held and before the start probes.
- Removing `forgetRefusedUpdate` left no caller, and the package compiles.
- The new tests: each has a deterministic wait or an `awaitDeadline` failsafe, and the synctest bubbles end cleanly. The fixer's red-check showed each fails with its code broken.
