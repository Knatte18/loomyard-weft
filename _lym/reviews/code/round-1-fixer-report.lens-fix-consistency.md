```yaml
lens: fix-consistency
outcome: reported
```

Task: fix-consistency lens over the round-1 fix set.

**LOW — `docs/dotnet-hub.md:109-111` (untouched twin of the changed farm-build text)**
- It still says the farm build runs "with its `env`".
- That is stale against the change in `farmRunRequest` (`internal/gatecli/farmattempt.go`) and the new `internal/gatecli/doc.go` farm paragraph, where the build now also gets the call's own `GOFLAGS` and tier-env values.
- It also omits that a farm build's timeout and crash read as the tier's, and that farm `wall` includes the build.
- The same facts were added to `internal/gatecli/doc.go` and not here.
- Evidence: `docs/dotnet-hub.md` line 111 reads "The build runs in its `dir` with its `env`, and its `gate.build.timeout_min` adds to the tier's bound."

**LOW — `internal/gatecli/doc.go:252` and `docs/dotnet-hub.md:68`**
- Both still say lym runs the build "once per call" with no farm qualifier.
- The farm paragraph that follows in `doc.go` and `docs/dotnet-hub.md:109` do cover the per-run build.
- This is the same fact that F7 qualified in `internal/gateslot/template.yaml` and `pattern/PATTERN-gate-slot.md`, so those two now read differently from these two.
- It is minor because the adjacent text corrects it.

Checked and consistent:
- `internal/gatecli/doc.go:270`, "with the build's `env` over the run's environment", still holds.
- `internal/gatecli/doc.go:633-635` is consistent with the added `wall` line.
- `docs/gate-farm.md` and `internal/gatecli/doc.go:508` agree on the build-only rule.
- The test table and the `farmBar` messages agree.

Throwaway repositories created: none.

Tool calls:
1. grep for "once per call" across the repo, to find twins of the F7 text.
2. Read `docs/dotnet-hub.md` lines 66-72 and 105-111, to see the unchanged farm-build wording.
