## Goal

```markdown
Two findings of the Landlock trials (`docs/research/platform/landlock-trials-2026-12.md`) about what the area's process carries in and what its tools try to reach.

## Open descriptors keep their rights (trial 7)

A descriptor opened for write before `landlock_restrict_self` keeps its rights: a new open gets `EACCES`, but a write and a truncate through the old descriptor succeed.
The closed area's design does not state that nothing opened before the restriction carries rights into the area.

Before the area's process restricts itself, close or mark close-on-exec every descriptor it does not mean to pass into the area, and state the rule in the design.
A test opens a writable file outside the allow list before the area starts and checks that no process in the area can write through it.

## Go telemetry is denied inside the area (trial 4)

Under the area's allow list, `go version`, `go env` and `go build` succeed with the baseline's output, but `openat ~/.config/go/telemetry/local/weekends` is denied; Go goes on without it.

Set `GOTELEMETRY=off` in the area's environment so Go makes no denied access, rather than leaving a denied open in every Go call.
```

## Scope

## Decisions

### Added after Discussion (parent, 2026-12-05): Drop the Go telemetry half

Decision: GOTELEMETRY is report-only on Go 1.26 and no environment value turns telemetry off, so the run sets nothing for Go telemetry; it records the finding in docs/research/platform/landlock-trials-2026-12.md (trial 4 and its preamble): the denied open of the telemetry file is harmless, since Go goes on without it. The descriptor half stands as the entry says.

Rationale: The writer found that cmd/go reads the telemetry mode only from its mode file; TEST_TELEMETRY_DIR leans on a test hook and 'go telemetry off' rewrites the operator's host file, so neither fits.

## Constraints

## Auto-mode assumptions

## Open risks

## Acceptance criteria
