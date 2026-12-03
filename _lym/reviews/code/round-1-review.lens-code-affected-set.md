```yaml
lens: code-affected-set
outcome: reported
```

Lens: code-affected-set. I traced each change the diff makes to everything outside its lines that reads or describes it.

**Change list: the affected set and whether the diff covers it**

1. **New envelope kind and message** (`shedrun.StartDriverStartingKind`, the handshake refusal in `internal/loomcli/start.go:511-514`)
   - Covered: the reader `battencli.childSpawnError`, its test `TestChildSpawnError`, and the handshake doc comment in `bootstrap.go`.
   - Covered: the refusal names a way forward (`lym loom status` / `lym loom start`), as `PATTERN-refusal-way-forward` requires, and no denied step.
   - Not covered: the `internal/loomcli/doc.go` enumeration of start/resume refusal kinds (lines 100-117).
   - Not covered: the start/resume refusal-kind paragraph of `docs/overview.md` (1282-1290).
   - Not covered: the `StartDriverStartingKind` doc comment claims `lym loom resume` too, but resume never produces this kind.
   - No other code reads the old message text; a grep found no hits.
2. **New sentinel `ErrChildDriverStarting` and the yield in `Call`'s mustSpawn branch**
   - Covered: the `battenshed/doc.go` paragraph and the `Call` doc's new lines 345-347.
   - Not covered: the `Call` doc's idempotence and "never stacks" claim (innerrun.go:353-354).
   - Not covered: the `Call` doc's "An error from deps.Spawn is a hard error" (innerrun.go:368).
   - Not covered: the `InnerRunDeps.Spawn` field doc's idempotence requirement (deps.go:169-170).
   - The other `deps.Spawn` callers are not changed and not described as changed: `resumeAwaitingChild` (innerrun.go:1093) and `binaryRestep` (innerrun_binaryrestep.go:137). Neither documents the new sentinel. Both reach the handshake only when the status reads as not halted, which their arms rule out, so I leave them alone.
3. **The `dispositionForHandshake` doc wording**
   - Not covered: a sibling comment in `internal/loomcli/smoke_test.go:587` still says "Only awaitRunLockDeadline is a genuine refusal". I'm reporting it as a NIT at most and leave it to the handler.
4. **PATTERN declarations**: the directive declares none, so nothing applies. **Commit trailers**: no `Pattern-Departure:` or `Loosened-Check:` trailers. `Root-Cause:` is present; the scope lens owns judging it.

**Findings**

- **MEDIUM**, consistency, `internal/battenshed/innerrun.go:353-354`. The `Call` doc still says a respawn is safe because the bootstrap is "idempotent against a live driver" and "never stacks a second driver". After this diff, a respawn while a late driver is alive but holds no lock spawns a second `lym loom drive`. The change description itself says "each respawn may start another driver"; the losing driver refuses at `drivewiring.go:51`. Evidence: innerrun.go:353-354, `summary.md` "Design decisions", start.go:469-480.
- **LOW**, consistency, `internal/battenshed/deps.go:169-170`. The `Spawn` field doc still requires Spawn to "be idempotent against a driver that is already alive". The diff's own new lines (deps.go:176-177) and the late-driver path show that a live driver without its lock gets a second driver from `lym loom start`. Evidence: deps.go:169-177, start.go:469-480.
- **LOW**, consistency, `internal/battenshed/innerrun.go:368`. The disposition paragraph still says "An error from deps.Spawn is a hard error, not Stuck" with no exception, though lines 345-347 and the code now treat `ErrChildDriverStarting` as a Yield. Evidence: innerrun.go:345-347, 368, 519-548.
- **LOW**, consistency, `internal/shedrun/paths.go:143`. The `StartDriverStartingKind` doc calls it the refusal of "`lym loom start` and `lym loom resume`". Only start's handshake emits it: resume spawns the Go driver with no handshake and succeeds at once. Evidence: start.go:509-514; resume.go:158-166; the grep shows the kind's only emitter is start.go:514.
- **LOW**, consistency, `internal/loomcli/doc.go:100-121` and `docs/overview.md:1278-1290`. Both list every retryable start/resume refusal kind (`owned_elsewhere`, `paused`, `driver_busy`, `driver_not_parked`, `merge_in_progress`) and how batten handles them. Neither gains `driver_starting`, the late-driver refusal, or batten's yield-and-adopt handling. The repository's rules ask that the docs for this kind of change land in the same diff. Evidence: doc.go:100-121; overview.md:1269, 1282-1290.

Tool calls:
1. Grepped the docs and stencils for sibling kinds and the old wording, and the refusal-way-forward pattern file, to find doc readers of the kinds and the refusal rule. My context lacked anything beyond overview.md 1262-1290.
2. Grepped the idempotence claims and read deps.go 160-180, because my context held only the diff hunk of the `Spawn` field doc, not its full text.

I created no throwaway repositories.
