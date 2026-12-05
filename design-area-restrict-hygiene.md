# The area closes descriptors it does not pass in before it restricts itself, and turns Go telemetry off

`area-restrict-hygiene` · Task · bug, process, shuttle · running · Code-Burler-Review

Two findings of the Landlock trials (`docs/research/platform/landlock-trials-2026-12.md`) about what the area's process carries in and what its tools try to reach.

## Open descriptors keep their rights (trial 7)

A descriptor opened for write before `landlock_restrict_self` keeps its rights: a new open gets `EACCES`, but a write and a truncate through the old descriptor succeed.
The closed area's design does not state that nothing opened before the restriction carries rights into the area.

Before the area's process restricts itself, close or mark close-on-exec every descriptor it does not mean to pass into the area, and state the rule in the design.
A test opens a writable file outside the allow list before the area starts and checks that no process in the area can write through it.

## Go telemetry is denied inside the area (trial 4)

Under the area's allow list, `go version`, `go env` and `go build` succeed with the baseline's output, but `openat ~/.config/go/telemetry/local/weekends` is denied; Go goes on without it.

Set `GOTELEMETRY=off` in the area's environment so Go makes no denied access, rather than leaving a denied open in every Go call.
