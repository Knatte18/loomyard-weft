```yaml
lens: code-affected-set
outcome: reported
```

My lens is code-affected-set: what the diff's changes force outside the lines it touches.

**Per change, the set I found:**

- **`gateslot.Config.NarrowingTrusted`** (new method)
  - Callers: `loomcli.gateNarrowingTrustedLookup`, the integration test's `gateLookupsOver`, and the stub in `TestFinalize_ChangeTrustsNarrowing`. Covered.
  - Rule doc: `pattern/PATTERN-gate-slot.md` now names the method and states its rule. Covered.
  - Hub config template: `internal/gateslot/template.yaml:24` describes what each flag narrows, not when Finalize adds it, so it is not made wrong. Covered.
- **`landingshed.Deps.GateNarrowingTrusted`** (new seam)
  - Wiring: `landingDeps` fills it from `verifySource.gateNarrowingTrusted`, which both `planVerifySource` and `darnVerifySource` set. `memberLandingDeps` goes through `planVerifySource`, so batch members get it too. Covered.
  - Seam-nil allowlists: `battencli/wire_seams_test.go` and `loomcli/wiring_seams_test.go` both gained the key. Covered.
  - `internal/testkit/envkit/envkit.go` leaves it nil, which runs the gate whole. No envkit test asserts a narrowed call. Covered.
- **`Finalize.gateAndFix` / `changeTrustsNarrowing`** (behaviour change: no narrowing for a beam or an untrusted change, and no `--diff` without a merge base)
  - Function doc and `internal/landingshed/doc.go`: updated. Covered.
  - `PATTERN-gate-slot.md` background: updated. Covered.
  - `PATTERN.md` one-liner for gate-slot: needs no change, and this round's directive declares no PATTERN changes. Covered.
  - `TestFinalize_NarrowsTheGateToTheDiff` up-to-date rows now carry a merge base and a changed set. Covered.
  - `internal/loomcli/arm.go:387-392`, the `verifySource` doc, still says a pawl run's Finalize call "is whole unless Finalize narrows the call with `--diff` or `--tier0-base`". **Left stale; see finding 1.**
  - `pattern/PATTERN-test-speed.md:160` speaks generally of "a landing `--diff` or `--tier0-base` narrows" and is still true. Covered.
  - `docs/overview.md` and `docs/dotnet-hub.md` hold no prose on Finalize narrowing. Nothing to update.
  - `internal/gatecli/doc.go` describes the flags, not who adds them. Covered.
- **Commit messages:** no trailers, and none are needed: no departure, no loosened check, and the change is a rule change rather than a bug fix with a root-cause trailer. The record does not ask for a bug fix.

**Findings**

1. **LOW · consistency** · `internal/loomcli/arm.go:389-391`
   - The `verifySource` doc still describes a pawl run's Finalize as narrowing with `--diff` or `--tier0-base`.
   - Only pawl runs get the beam landing record seam (`internal/loomcli/landingdeps.go:93-94`), and `changeTrustsNarrowing` refuses to narrow whenever that seam is set (`internal/landingshed/finalize.go:1399`). So a pawl run's Finalize now always runs whole.
   - Fix: say the pawl run's Finalize call runs whole, since a beam's landing never narrows.

2. **NIT · consistency** · `internal/landingshed/doc.go:90` and `internal/landingshed/finalize.go:1291`
   - Both still open with "when three things hold" for the `--diff` narrowing. The new sentences add two more conditions (a merge base was read, and the changed files are trusted) a few lines later.
   - The text is qualified rather than wrong, but the count is now a stale tally.
   - Fix: drop "three".

**Tool calls**

1. Grep for files naming `--tier0-base`, `DiffCall` or `--diff`, to find docs, templates and tests beyond the manifest that describe the narrowing.
2. Grep the narrowing prose in `template.yaml`, the `gatecli` docs, `arm.go` and `PATTERN-test-speed.md`, to check whether they now contradict the new rule.
3. Read the `arm.go` comment and grep `docs/overview.md`, `docs/dotnet-hub.md` and the `PATTERN.md` gate-slot line, for a closer look at the docs found in call 2.
4. Grep `docs/overview.md`, `docs/dotnet-hub.md` and `PATTERN-test-speed.md` for Finalize narrowing prose, which call 3's filter had missed.

I created no throwaway repository.
