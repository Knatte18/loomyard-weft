```yaml
lens: code-affected-set
outcome: reported
```

Task: code-affected-set lens. For each change in the diff, find what reads, calls or describes it, and say whether the diff kept it right.

**Affected set per change**

- **`IsExemptCommand` and `RootCheck` now take `args`:** the callers are `cmd/lym/main.go:189`, `:193` and `:258`, and every one passes `args`. No other caller exists in the repo. The doc comments in `internal/areacli/doc.go:83` and `guard.go` were updated. Covered.
- **`config area` and `beam start` added to the exempt list:** `internal/areacli/doc.go:83-84` and `docs/overview.md:1074` (the "one config verb" line) were updated. The overview names no other exemption list. `docs/overview.md:892` describes the `lym s` shortcut as `lym adopt --here --no-orch`, then `lym beam start`, then `lym reed attach`; it runs adopt first, and adopt stays refused over an area hub. That was already so before this diff and the Sketch does not ask for it, so no finding. Covered.
- **New `beam-start` verb and `servedVerbs`:** `protocol.go` lists it, `supervisor.go` `handle` dispatches it, `docs/overview.md:1098` lists it among the served verbs, and `areaengine/doc.go` describes it. No test or fixture lists the served verbs. Covered.
- **`Request.PID`, `StartRequest.Output`, `BeamStartAll`, `BeamStartOutput`:** these are new fields and names, read only by `beamstart.go` and `supervisor.go` `beamStart`. Each JSON field is `omitempty`, so callers of the old shape are unaffected. Covered.
- **The `unboundedWaitFiles` list in `cmd/lym/daemonwakeups_test.go`:** `beamstart.go` was added to it. `pattern/PATTERN-daemon-wakeups.md` § "What counts" lists each unbounded wait, `internal/areaengine/supervisor_linux.go` included, and has no line for the new wait. **Not covered: F1.**
- **The way forward in `refuseBootOutsideArea`, now `lym beam start`:** no test asserts the old or the new text. `refuseBootWithoutAreaFile` in `internal/hubgeom/areaboot.go:137` still names "`lym area init`, then `lym area start` and `lym reed attach`". That still works, but it is the two-verb start the Sketch replaces with one. **Partly covered: F2.**
- **New `warnUnusedAreaFile` warning:** `internal/hubgeom/doc.go` and `docs/overview.md:1078` describe it. It is reached through `ReedGeometry` from many verbs and daemons (dobbywire, the reed watchdog, creel delivery, orchroute), as the docs say ("every verb that tells reed its geometry"). The docs match the code. Covered.
- **`lym beam start` Long text and `beamcli/doc.go`:** both were updated. Covered.
- **Wording of the `area_test.go` comment about the switch going off from a pane:** updated. Covered.
- **Commit messages:** the range has no `Pattern-Departure:`, `Loosened-Check:` or `Root-Cause:` trailers, and none is needed. Commit 95360327's "looking at most once a second" matches the code (the first look comes after 1s, then the wait backs off to 4s). The directive declares no PATTERN changes. Covered.
- **Stencils, specs and skills:** `contracts/` and `plugins/` say nothing about starting an area hub from a host shell or about the guard exemptions. Nothing to update.

**Findings**

- **F1.** Severity LOW, class consistency, location `pattern/PATTERN-daemon-wakeups.md` § "What counts".
  - The new unbounded wait (`awaitProcessEnd` in `internal/areacli/beamstart.go`, a poll from one second that doubles to four and spawns nothing) joined the scan list in `cmd/lym/daemonwakeups_test.go:79`. The background's list of unbounded waits has no line for it.
  - Evidence: `pattern/PATTERN-daemon-wakeups.md` (grep for `beamstart` or `areacli` finds nothing) and diff piece `001-cmd-lym.diff:9`.
- **F2.** Severity LOW, class consistency, location `internal/hubgeom/areaboot.go:137`.
  - The way forward of `refuseBootWithoutAreaFile` still says to run `lym area start` and `lym reed attach` after `lym area init`. The rest of the diff makes `lym beam start` the one host-shell verb that starts an area hub (`refuseBootOutsideArea` at `areaboot.go:130` and `docs/overview.md:1076`).
  - Evidence: `internal/hubgeom/areaboot.go:137`, against `:130`.

**Tool calls**

1. Grep for "reed attach" next to "area start" across the repo, served-verb lists and exemption docs: to find stale wording and other lists of verbs or exemptions, which my context lacked.
2. Grep for the boot refusal text in tests, for `lym area start` in docs, contracts and plugins, and for beamstart in the wakeups background: to find tests and docs that assert or describe the changed text.
3. Read the `lym area start` and `lym beam start` lines in `docs/overview.md`, the `areacli/doc.go` guard paragraph and the area group's Long text: to check that their wording matches the code.
4. Grep `docs/overview.md`, contracts and plugins for exemption or refusal wording: to rule out another description of the guard that needed an update.

I created no throwaway repositories.
