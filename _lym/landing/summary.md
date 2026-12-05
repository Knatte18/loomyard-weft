# Close inherited descriptors before the area restricts itself

A descriptor opened for write before `landlock_restrict_self` keeps its rights: a new open gets `EACCES`, but a write or truncate through the old descriptor succeeds (trial 7 of `docs/research/platform/landlock-trials-2026-12.md`).
The closed area's design did not say that nothing opened outside the area carries rights into it, and the code did not enforce it.

## What changes

`areaengine.Restrict` now closes every inherited descriptor above standard error before it sets `no_new_privs`, applies the Landlock ruleset and installs the seccomp filter.
This covers the launcher and the attach client, which share that sequence.
The only descriptors that cross into the area are standard input, output and error, and the launcher's socket to its supervisor.

`closeInheritedDescriptors` lists the descriptors under `HostProcRoot`'s `self/fd` and closes each one above standard error that is not close-on-exec.
Go opens its own descriptors close-on-exec, so one without the flag came in through an exec.
Every descriptor left above standard error is close-on-exec, so no program the process starts or becomes receives one.
The listing's own descriptor is already closed when the loop reaches it, and an `EBADF` there is skipped.
Any other failure, to list the directory, read a descriptor's flags or close one, is returned and `Restrict` fails rather than restricting with a descriptor open.

The rule is stated in `internal/areaengine/doc.go` and in the area section of `docs/overview.md`.

## Go telemetry is left as it is

Trial 4 found that `openat ~/.config/go/telemetry/local/weekends` is denied under the area's allow list, and Go goes on without it.
The change sets no `GOTELEMETRY` value for the area.
On Go 1.26, `cmd/go` reads its telemetry mode only from its mode file, and `GOTELEMETRY` is a report-only `go env` value, so no environment value turns the open off.
The two other ways fail too: `TEST_TELEMETRY_DIR` leans on a test hook, and `go telemetry off` rewrites the operator's host file.
The denied open is harmless, and the finding is recorded in the trials report's outcome and in `docs/research/README.md`.

## Tests

- `internal/areaengine/restrict_linux_test.go` runs a restricted child that inherits a descriptor opened for write on a file outside the allow list, and checks that the descriptor is closed and no write through it succeeds.
  `testmain_test.go` lets the test binary run a named child body when `AREAENGINE_CHILD` is set.
- `internal/areacli/area_test.go` is the end-to-end check.
  It opens a writable file outside the allow list before the area starts, scans `/proc/<pid>/fd` of every process inside the area,
  and fails when one holds the file open for write.
  It also proves that the launcher's carried descriptor reaches the supervisor, and reports descriptor link errors.

## To check by hand

- The tests need a Landlock ABI 9 kernel.
  They were not run on another kernel, and on one below ABI 9 the area refuses to start in any case.

## Merge danger

**Door:** two-way
**Blast radius:** areaengine
