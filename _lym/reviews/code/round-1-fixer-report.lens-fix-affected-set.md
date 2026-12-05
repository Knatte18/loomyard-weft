```yaml
lens: fix-affected-set
outcome: reported
```

Fix-affected-set report: F1, F3 and F4 checked; F2 has no set premise and F6 is a single line. One finding.

**Finding 1 — LOW — `internal/dobbyengine/doc.go:208`**
- Changed text it concerns: the F1 fix, which widened the binary-check guard to `d.teardown == nil && d.cacheTrim == nil`, and the new doc.go build cache bullet saying the check waits for a trim in flight.
- Summary: a twin sentence in the same doc.go still says only a teardown holds the binary check.
- Evidence: grep for teardown/cut-short wording shows `internal/dobbyengine/doc.go:208: A teardown in flight holds the binary check until it ends.` The fix did not touch it.
- A reader of the teardown section now gets an incomplete rule.

No gap found for the other two sets:
- **F1:** `CheckBinary(` has a single production call site, `loop.go:749`, and it carries the widened guard. The tests that pin teardown's hold of the check are `leftover_test.go:207`, `loop_worktreegone_test.go:142` and `loop_worktreegone_test.go:246-291`. None of them wires `TrimBuildCache`, so a nil `cacheTrim` leaves them unchanged. No test pins the new hold on a trim in flight, but the rubric makes that gap a non-finding.
- **F3:** the only "every tick whatever else is held" claims were `loop.go` (tick doc) and `doc.go` (bullet), and both are reworded. The remaining `whatever else is held` hit, `loop.go:816`, concerns the push summary, not the trim.
- **F4:** the build cache trim now appears in the overview at lines 306, 317 and 933. `docs/overview.md:894` lists the cleanup trim without the dobby, which is a cleanup-verb list, not a dobby-duty list. `internal/beamcli/doc.go` has no dobby-duty list naming it.

Calls made:
1. Grep of `CheckBinary(` in non-test Go under `internal`, to confirm the F1 guard is the only call site; my context had only the `loop.go` span.
2. Grep for teardown-hold and trim-every-tick phrasings across `internal` and `docs`, to find twins of F1 and F3 outside the read spans.
3. Grep for dobby-duty and build cache mentions in `docs`, `README` and package docs, to rerun F4's search. No throwaway repositories created.
