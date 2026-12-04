# Record area cgroup cases from a booted area

`area-scope-recordings` · Note · enhancement, testkit

## Seen (2026-12-01)

`area-creel-identity`'s Code-Review round 1, finding F3: `internal/areaengine/testdata` held status and cgroup files recorded from the real kernel,
but no recording existed of an area scope (`lym-area-<key>-<kind>-<pid>.scope`),
of a removed scope under an unreaped process (ending ` (deleted)`), or of a cgroup with no v2 line.

## Built (read 2026-12-04, after `area-seccomp-core`, `b0f0b3fdc`)

The recordings lie in `internal/testkit/prockit/testdata`, listed in its `SOURCES.md`:
area scopes of the pane, attach and supervisor forms and the ` (deleted)` ones, made with `systemd-run` or `busctl` under area scope names rather than from a booted area.
`internal/areaengine/inside_test.go` reads them, and the row for a process in a scope of the key with its area file absent is written.

## Left

Only the cgroup file with no v2 line is unrecorded: `SOURCES.md` states that the host has no v1 hierarchy to record it from.
