```yaml
lens: fix-affected-set
outcome: reported
```

Task: check the sets the fix had to cover, for F7 (refusals naming the old two-verb start), F8 (wakeups scan list) and the F3 and F4 call sites.

Findings:

- **LOW**: `internal/hubgeom/areaboot.go:102`, the `RefuseSpawnOutsideArea` refusal text.
  - It still says "run `lym area init`, then `lym area start`, from a host shell".
  - That is the same condition as the F7 text (area.enabled on, no area file) and the same old two-verb route.
  - The review named only `refuseBootWithoutAreaFile`, and the fix changed only that one.
  - It is a daemon-start refusal rather than a server-boot one, and `lym area start` alone still works. So this is a stale sibling a reader would notice, not a wrong behaviour.
  - Evidence: grep for `lym area start` over non-test Go files.

- No findings for the rest of the sets:
  - F4: `start(` has one caller, the RunE. The exclusive text now exists only there; `hubstop.go:78` is a separate `beam stop` text.
  - F3: `BeamStartFromHost` has one call site, `cli.go:382`. `bootAnswerTimeout` is in the same package.
  - F8: `cmd/lym/daemonwakeups_test.go:79` already lists `beamstart.go`.

- Unchecked: F9 and F6 (no set premise), and F5.

Calls made:
1. Grep for `lym area start` in Go and markdown files, excluding tests. This was to find sibling refusals for F7, and my context held only the one file.
2. Grep for `beamstart` in `cmd/lym/daemonwakeups_test.go`, and for `BeamStartFromHost` and `VerbBeamStart` callers. This was to cover the F8 scan list and the F3 and F4 call sites.

I created no throwaway repositories.
