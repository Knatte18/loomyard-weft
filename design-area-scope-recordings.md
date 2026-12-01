# Record area cgroup cases from a booted area

`area-scope-recordings` · Note · enhancement, testkit

Depends on: [`area-creel-identity`](design-area-creel-identity.md), [`area-seccomp-core`](design-area-seccomp-core.md)

## Seen (2026-12-01)

`area-creel-identity`'s Code-Review round 1, finding F3: `internal/areaengine/testdata` holds status and cgroup files recorded from the real kernel,
but no recording exists of an area scope (`lym-area-<key>-<kind>-<pid>.scope`),
of a removed scope under an unreaped process (ending ` (deleted)`), or of a cgroup with no v2 line.
No area had booted on the machine to record them from,
so those cases stay hand-written constants in `internal/areaengine/inside_test.go`,
and the row for a process in a scope of the key with its file absent is not written.

## Idea

Once an area boots, record those three cgroup cases into `internal/areaengine/testdata`,
replace the hand-written constants with the recordings, and add the missing row.
