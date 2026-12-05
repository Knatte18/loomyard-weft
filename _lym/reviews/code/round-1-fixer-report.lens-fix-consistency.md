```yaml
lens: fix-consistency
outcome: reported
```

Task: check the fix's agreement with sibling text and code around the Codex compaction limit and the Claude floor.

Findings:

1. LOW — `internal/shuttleengine/codexengine/codexengine.go` (`autoCompactShareOfCap = 9`, used as `spec.ContextCap * autoCompactShareOfCap / 10`). The constant's doc says "in tenths", but the denominator 10 is a bare literal at the use site, away from the constant. Changing the share's unit in one place leaves the other stale. The reviewer's fix named a numerator and a denominator, so a named denominator would match it. Evidence: the constant block and the `autoCompactTokens:` line in `Prepare`.

Checked and consistent, no finding:
- `command.go:65` and `command.go:96` describe `autoCompactTokens` as the size at which Codex compacts. That stays true, because the field now holds the lowered limit.
- `command_test.go:36` builds `launchLine` directly with 90000, which matches 9/10 of the 100k piecer cap.
- `docs/overview.md` (the piecer paragraph and the new shuttle-section sentence) and `internal/dobbyengine/doc.go:252` agree with the lowered Codex limit.
- `piecer.go:47` and `piecer.go:210` ("stays under 100k whatever model") are now true on Codex.
- `spec.go:77-79` ("compacts before its context grows past it") is consistent with the lowered limit.

One gap I could not settle: no Codex test covers the `Prepare` path that applies the share. `command_test.go` only builds `launchLine` directly. Dropping the share would break no test. The rubric's critical-case bar is not met, so I do not count it as a finding.

Tool calls:
- grep and sed (one call) over `piecer.go`, `doc.go`, `spec.go`, `command.go` and the codex tests: to find sibling descriptions of the cap, which my context lacked for `spec.go`, `piecer.go:210`, `doc.go` and `command.go`.

No throwaway repositories created.
