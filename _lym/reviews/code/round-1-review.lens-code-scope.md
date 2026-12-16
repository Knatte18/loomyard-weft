```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens, tracing each change in the diff to the goal points in the decision record.

**Decisions** (decision record alone, with no `Added after Discussion` entries; the goal points come from `## Goal`):
- **G1:** `lym tender pause`, `resume` and `revive` get the `internal/sandboxhub` permit. A run session may act on any pair, or the whole hub, of a hub that its own hub lists in `creel.sandbox_hubs`.
- **G2:** On its own hub the caller keeps its current reach: an agent reaches only its own pair.
- **G3:** The check stays a guard against a mistaken call, as `sandboxhub` states.

**Changes, each traced:**
- **C1** `internal/tendercli/cli.go` `refuseCaller`, `refuseOutsideOwnReach` and `refuseCallerIn`: the own-hub reach is checked first, then `sandboxhub.RunMayWrite(strandName, location.HubPath)`.
  - It traces to G1 (cli.go:73-86, 139-142). An empty slug reaches the sandbox check because `refuseOutsideOwnReach` refuses it at cli.go:97/108.
  - It traces to G2 because the own reach is unchanged at cli.go:91-111, and `Permits` returns false when the target is the session's own hub (sandboxhub.go:34).
  - It traces to G3 because the check still reads only the strand name (sandboxhub.go:10-11).
  - All three call sites go through `refuseCallerIn`: cli.go:235, 342 and 417.
- **C2** The new section of `TestPauseAndResume_ApplyTheCallerRules` in `internal/tendercli/cli_test.go`, plus its import and header edits: forced by C1.
- **C3** The `# Callers` section of `internal/tendercli/doc.go`: forced by C1, because the old text said every hub-wide or other-slug call is refused.
- **C4** The package doc of `internal/sandboxhub/sandboxhub.go`: forced by C1, since it lists what the permit covers.
- **C5** `internal/creelconfig/doc.go` and `internal/creelconfig/template.yaml`: forced by C1, since they describe what a `creel.sandbox_hubs` listing grants.
- **C6** `docs/overview.md` (the module-tree row, the tender section and the creel section): forced by C1.

**Decisions, each built by:**
- G1 is built by C1, with C2–C6 following from it.
- G2 is built by C1 (`refuseOutsideOwnReach` is unchanged, and `Permits` excludes the session's own hub).
- G3 is built by C1 (no new identity source) and stated in C4.

**Findings:** none. Every change traces to G1–G3 or is a doc or test edit that C1 forces. Every goal point is built, and neither commit carries a `Pattern-Departure:` trailer.

**Tool calls:** none.
