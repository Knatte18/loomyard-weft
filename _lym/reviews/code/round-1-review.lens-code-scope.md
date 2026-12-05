```yaml
lens: code-scope
outcome: reported
```

Task: the code-scope lens, which traces the diff's changes to the Goal points of the decision record.

**Per decision (Goal points; the record has no `Added after Discussion` entries)**
- **G1.** Record a pass against its tree hash, gate key and tiers.
  - Built by C1.
  - The key is the tier fingerprint, module dir, args and held tests. The gate key is not part of it.
- **G2.** Before any row runs a gate, look for a matching pass and reuse it in place of a new run.
  - Built by C1 and C2: `openGreen` joins the hub record, and `runTest` wires it in.
- **G3.** Any change of the tree or the tiers still runs the gate.
  - Built by C1: lookups filter on the tree through `onTree` and `covered`, and the fingerprint changes when a tier changes.
- **G4.** List every place in darn, jacquard and a beam's landing that runs a gate, with a verdict per place, and cover each such place.
  - Built in `_lym/landing/summary.md`, section "Where a gate runs…". Coverage comes from C1 and C2, because every site reaches `lym gate test`.
  - The list is partly complete (see F2).

**Per change**
- **C1.** The hub green record: `hubGreenFileName`, `hubGreenTreesKept`, `recordHubGreen`, `updateGreen`, the `joined`/`withOnHub`/`onTree` split, `greenRun.hubPath`, the `openGreen` join and the `recordPass` hub write in `internal/gatecli/green.go`. Traces to G1, G2 and G3.
- **C2.** `hubGateDirOf` (green.go), the `run.go:121-123` wiring and `hubgeom.GateDir` (`internal/hubgeom/gateslots.go:15-19`). Traces to G2.
  - `GateSlots` now takes its pool directory from `GateDir`. That is forced: it shares the helper C2 introduces, and behaviour is unchanged.
- **C3.** `runsCovering` lists each log once (green.go:105-120). Forced by C1, since the worktree and hub records both hold the same pass.
- **C4.** The comments in `doc.go`, the green.go header and `pattern/PATTERN-gate-slot.md` "Gate carry". Forced by C1, because they would otherwise go stale.
- **C5.** Tests: the `green_test.go` hub prune row, the `green_integration_test.go` hub carry subtest and hub-entry assertions, the `scopes_integration_test.go` `removeGreen` hub reset and the call before the prime, and the `farmroute_integration_linux_test.go` call to the new signature. All forced by C1 and C2.

Every change traces to a decision or is forced by one.

**Findings**

1. **F1. LOW, class `decision`.** Location: `internal/gatecli/green.go:212-215` (the `joined` sameKey check) and `:294-296` (`covered`).
   - Summary: the hub record reuses a pass across gate keys. A tier passed under one key, such as `darn-write`, carries for another key, such as `finalize`, in another worktree.
   - The Goal asks for a lookup of "the same tree, key and tiers". It names Finalize in its list of gate places but does not ask for reuse across keys.
   - The change description records this as a deliberate design decision (`_lym/landing/summary.md:43-45`).
   - The safety bound holds: the fingerprint and `exactTreeOnly` still apply.
   - Because the scope is wider than the Goal's literal key, the parent rules on it.
   - Fix: defer to the run's parent to accept tier-level keying, or to narrow hub reuse to the same gate key.
2. **F2. LOW, class `scope`.** Location: `_lym/landing/summary.md:19-39`.
   - Summary: G4 asks for a verdict on every place in jacquard (arras) that runs a gate. The list names only Weaver's `card`, `batch` and plan-level verify gates.
   - Arras's implementer can be Webster (`internal/shedrecipe/entries_implementer_test.go:18`, `arras.implementer` = webster). Webster's `final` gate and Webster-Burler-Fix's `round` gate are missing from the list.
   - Harden-Burler-Fix is also missing. Its call passes `--no-carry` (`internal/loomcli/hardenwiring.go:249`), so it never reuses a pass, and the list should say that.
   - Evidence: `pattern/PATTERN-gate-slot.md:96-117` lists these sites.
   - Fix: add an entry with a verdict for Webster's `final` and `round` gates and for Harden-Burler-Fix's no-carry gate.

I created no throwaway repositories.

Tool calls:
- `grep` over `internal/shedrecipe` for Webster, Harden and other gate rows in the arras and darn recipes. My context did not show which gate sites the arras recipe reaches.
