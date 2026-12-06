```yaml
lens: code-affected-set
outcome: reported
```

Lens: code-affected-set. Scope: everything outside the amendment's touched lines that its changes force.

**Per change: the affected set and whether it is covered**

1. **`newWiredPairFixture` now copies the `loomcli-wired-pair` hubforge template.** Its signature is unchanged and it returns the same slug through `wiredPairSlug`.
   - Covered: the 14 callers in `smoke_drivingsurface_test.go`, `smoke_prebootstrap_integration_test.go`, `smoke_gate_test.go`, `smoke_recordseedresume_test.go`, `smoke_attachprobe_test.go`, `smoke_resumearming_test.go`, `smoke_test.go` and `smoke_bootstrapwiring_test.go`.
   - Covered: `hubforge.CopyRegistered` (`internal/hubforge/template.go:432-465`) moves each copy to its own temp directory, rewrites its paths and keeps every checkout clean. Callers get the same isolation the old `CopyHub` plus per-test seeding gave them.
   - Covered: PATTERN-test-isolation ("hub fixtures via `hubforge`") is followed.
2. **`badReedUpRegistration` now shares the `providerlessPairRegistration` builder.** It produces the same config and the same pair, and `badReedUpSlug` still equals `"loom-smoke-task"`.
   - Covered: the `arrasrecord_integration_test.go` callers at lines 92-219 (`newBadReedUpFixture`, `badReedUpSlug`) see the same template contents.
3. **`TestLoomResumeReconcilesTheHubConfigBeforeArming` is folded into `TestLoomFailedReedUpRefuses`.**
   - Covered: the old name survives only in `docs/research/speed/...` (`report.md`, `calls.tsv`, the redundancy JSON files). These are measurement reports, which prose's exception exempts.
   - Covered: no tier list, gate config or doc names the test.
   - Covered: the `smoke_resumearming_test.go:1-4` header ("The reconcile half … The integration tier pins it") still holds, since the reconcile half is now the first subtest at tier 1.
   - **Not covered:** the comment and assertion inside `requireStartRefusal` (finding A1).
4. **`battencli/wire_seams_test.go` gains `"CommentLintExtensions"` in `intentionallyNil`.** This is forced by the settled `shedrecipe.Env.CommentLintExtensions` (`internal/shedrecipe/recipe.go:130-132`); its one reader is the verify gate (`entries_gate.go:305`). Covered.
5. **The merge `02f7784d0` (`cmd/lym/filelength_test.go` ratchet values).** These are the parent's own lowered entries for `orchcli/start.go` and `orchengine/watcher.go`, so they are not this lens's subject. Covered.
6. **Commit messages and departures.** `81d2d5843` carries no `Pattern-Departure:` or `Loosened-Check:` trailer. Its claim "Each case keeps its assertions" is literally true but not in effect (A1).

**Findings**

- **A1 — MEDIUM, class consistency.** Location: `internal/loomcli/smoke_prebootstrap_integration_test.go:262-266` (inside `requireStartRefusal`).
  - Summary: the fold leaves the start-refusal stamp check and its comment behind on a hub the resume subtest has already stamped. "The start gate reconciles the hub's config before reed comes up, so the stamp exists although the verb refused" is now neither what makes the stamp exist nor checked.
  - Evidence: the resume subtest asserts the stamp is written at `smoke_prebootstrap_integration_test.go:234`, before any `requireStartRefusal` call at lines 293, 301 and 306+. Before `81d2d5843`, each start case ran on a fresh, unstamped `newBadReedUpFixture` copy.
  - No other test in `internal/loomcli` asserts `hubStampPath` after `loom start`. The other assertion sites are lines 199, 219 and 234, all on resume, and `smoke_resumearming_test.go:42`, also on resume.
  - The commit message's "Each case keeps its assertions" (`81d2d5843`) and the summary's "without dropping an assertion" claim the check survives, and neither carries a `Loosened-Check:` trailer.

Tool calls:
1. grep for the folded test's old name, `newWiredPairFixture` callers and `CommentLintExtensions` in battencli and shedrecipe: to find the affected set (the output overflowed).
2. The same grep as a file list: to get the names without the overflow.
3. A grep for `CopyRegistered` that failed on a wrong guessed path: needed hubforge's copy contract, which my context lacked.
4. `internal/hubforge/template.go:421-486`: to confirm the template copy isolates each caller.
5. A grep for `newBadReedUpFixture`, `badReedUpSlug` and `wiredPairSlug` users: to check the callers outside the folded test.

No throwaway repository was created.
