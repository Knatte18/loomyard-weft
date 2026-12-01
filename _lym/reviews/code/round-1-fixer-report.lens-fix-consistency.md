```yaml
lens: fix-consistency
outcome: reported
```

Task: check the change set through the fix-consistency lens, meaning stale siblings and twins left unchanged.

**Findings**

1. **MEDIUM** — `internal/farmserve/doc.go`, Runner section: "It then takes the entries the caller sent, which leave out every entry the caller's session gave it unchanged."
   - F1 changed the caller to send each gate-set name whatever the session holds. The `farmRunRequest` doc, `gatecli/doc.go` and `summary.md` were all updated, but this twin was not.
   - The sentence now states a rule the caller no longer follows.
   - It should say that the caller leaves out only entries that carry no gate-set name and that the session holds unchanged.

2. **LOW** — `_lym/landing/summary.md`, Tests section: "`TestFarmRunRequest` gains a session-only variable that is left out, and a variable the gate changed that is still sent."
   - The test now also pins hub, build-server and tier entries equal to the session's, and the `SHADOW` last-wins case.
   - The line describes the old rows only.

3. **LOW** — `_lym/landing/summary.md`, Tests section, filter-row bullet: "a `prlimit64` that asks for the old core limit ... all refused with `EPERM`".
   - The probe now sends `{0,0}` and has `prlimit64-skip`, `prlimit64-read` and `core-limit-kept` rows. The skip and read rows end `allowed`, not `EPERM`.
   - The bullet also still says `ulimit -c 0` exiting 0 belongs to the filter row. That check now sits in a subtest that skips under a hard core limit of 0.
   - The same section's "14 passed, 0 failed" count is now stale. It is a measurement report, so I would not count it.

No other disagreement found. `sandbox_linux_other.go`, the amd64 and arm64 constants, the `LimitCoreDumps` doc, the doc.go "Bound:" sentence (consistent with F11 deferred) and the `PATTERN-gate-farm.md` clause map (its `TestRunnerNamespacesAndMounts` claim matches the "loopback alone" assertion at `namespace_integration_linux_test.go:69`) all agree with their surroundings.

Tool calls: none; my context already held every file I needed.
