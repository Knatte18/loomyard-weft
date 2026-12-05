```yaml
lens: code-affected-set
outcome: reported
```

Task: code-affected-set lens. For each change the diff makes, find what reads, calls or asserts it and check whether the diff leaves any of it wrong.

**Per change, the set found and whether it is covered:**

- **New `State.CompactSendingAt` (`compact_sending_at`) and `State.RestAfterAbort` (`rest_after_abort`):**
  - Writers are `enter`, `tickIdle`'s cycle start and `ResetForFreshLaunch` (all reset them) and `tickCompacting` (sets them). All are in the diff. Covered.
  - Readers are `tickIdle` (`requestAtRest`) and `tickCompacting` (`turnEndAfterSending`). Covered.
  - `toIdle` keeps `RestAfterAbort` across the return to idle, which is what the change wants. Covered.
  - `internal/orchcli/status.go:61-65,156` shows neither key. Nothing asks for them there, so nothing is stale.
  - Tolerant records: the new keys are additive, and an older binary ignores them. Covered.
- **New abort reason `the compact ended without completing`; `compaction timed out` moved into a named constant:**
  - `doc.go:154-155` names both reasons.
  - Tests assert them at `watcher_compact_test.go:606,655,659,707`.
  - `status.go:65` prints the reason as free text.
  - Covered.
- **New compacting exit on a turn end after the typed `/compact`; both aborts set `LastDeferral` and `RestAfterAbort`:**
  - `doc.go:153-156` documents it.
  - `docs/overview.md:830` only summarises refresh and distill, so it stays true.
  - `template.yaml:9`'s `handoff_timeout_s` comment keeps its meaning.
  - The gate passed with existing compacting tests unchanged, so no existing test asserted the old behaviour (staying in compacting).
  - Covered.
- **`tickIdle` trigger selection: a held hard cap yields to a request, and a request can start at rest after an abort:**
  - `doc.go:102` and `doc.go:123-124` describe it.
  - The comment that moved from the old `tickIdle` body is kept in place.
  - The held-trigger tests (`TestCompact_TimeoutReturnsToIdleAndHoldsAutomaticTriggers`, `TestCompact_TimeoutHoldsSoftTrigger`) are unchanged and pass.
  - Covered.
- **Compacting phase moved to `watcher_compact.go`:**
  - The file header sits before `package` with a blank line, as the file-level form requires.
  - `doc.go` stays package-only.
  - `cmd/lym/filelength_test.go` ratchet entry is lowered to 1463, which matches `wc -l` of `watcher.go` (1463). `watcher_compact.go` is 248 lines, under the 1000-line cap.
  - No PATTERN or `pattern/` file names `watcher.go`.
  - Covered.
- **Config key names in comments:** `doc.go` writes `orch.soft_idle_s` in full module form, per `PATTERN-config-key-names`. Covered.
- **Commit messages and departures:** the one commit carries a `Root-Cause:` trailer naming the defect the diff removes (`tickIdle` needed a fresh turn end, and the held hard trigger shadowed the request). It has no `Pattern-Departure:` and no `Loosened-Check:` trailer, and needs neither. Covered.
- **Declared PATTERN changes:** the directive declares none, so there is nothing to land.
- **Stencil wording:** the diff changes no stencil.

**Findings:** none.

Tool calls:
1. grep for `compacting`, `handoff_timeout_s` and `last_abort_reason` across docs, code and templates, to find readers and describers outside the manifest.
2. grep of compacting, abort and config mentions in `docs/overview.md`, `template.yaml`, `config.go` and `status.go`, plus PATTERN references to `watcher.go`, to check them against the change.
3. grep of `compact` in `docs/overview.md`, PATTERN references and `status.go` fields, to narrow call 2's oversized output.
4. Read of `internal/orchengine/doc.go:96-157`, the full idle and cycle rules around the diff's hunks, which the manifest held only as diff fragments.

Throwaway repositories created: none.
