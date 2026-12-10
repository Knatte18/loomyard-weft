```yaml
lens: code-affected-set
outcome: reported
```

Task: the code-affected-set lens, covering everything outside the diff's own lines that its changes force.

**Per-change affected set**

- **New `ORCH.md` file and `OrchPromptFileName`.**
  - Covered: `docs/overview.md`, `heddleengine/doc.go`, `PATTERN-heddle-instructions.md` (background), `heddlecli` (`cli.go` help, `doc.go`, `verbs.go` remove help and `storeFile` doc), the `cmd/lym/main.go` comment, the replayer file header, and the `walk.go` doc.
  - Not covered: the `saveLocked` doc comment at `internal/heddlecli/verbs.go:666` still says the lock "also covers the overview it renders". It now renders two files (F1).
  - Exempt: `docs/research/loom/lym-state-map-2026-11-15.md` is a dated snapshot.
  - No `PATTERN.md` one-liner changes and no other `pattern/` file names Bolt-root heddle files.
- **`Replayer.Claims` now claims `ORCH.md`, and `Apply`'s `Empty` now counts the `ORCH.md` render.**
  - Callers `claimantOf` and `runByEntryApply` are generic and need no change.
  - `replayer_test.go:79` (`NameAndClaims`) and the `Empty` tests at :157–253 still hold, because test binaries install no reader and `RenderOrchPrompt` returns false. The `ORCH.md` claim itself is unasserted; that belongs to the code-tests lens.
- **`renderHeddleOverview` became `renderHeddleFiles`, plus the `ORCH.md` snapshot.** There are no other callers. The integration tests at `ensure_integration_test.go:846–910` and `ensure_crossmodule_integration_test.go:82` assert `HEDDLE.md` only. They stay valid, since no reader is installed under test.
- **`writeChanged` extracted from `RenderOverview`.** The outputs are byte-identical and the error text is unchanged in substance. Covered.
- **`saveLocked` now renders `ORCH.md`.** The help texts and `doc.go` are updated. The doc comment at verbs.go:666 is not (F1).
- **`orchengine` `roleValues`, `HubRole`, `SideFile`, `listedSideFiles`.** `orchengine/doc.go` is updated, and `RenderRoleFile` is the only other caller of `roleValues`.
  - The `orch-role.md` header comment describes `RenderRoleFile`'s render only. It is still true and has no doc obligation for `HubRole`.
- **The `engineterms_test.go` allowlist keys.**
  - The scan regex is case-insensitive (`contracts/stencils/engineterms_test.go:51`).
  - `orchPromptIntro` holds "system prompt", and `orchPromptText` holds "## System prompt". Both keys match real declarations and neither is stale.
- **New `cmd/lym/orchrolereader.go` and `InstallOrchRoleReader`.** It sits beside the `passagereader.go` precedent in `cmd/lym`, so it fits `PATTERN-cli-cobra`.
  - `PATTERN-heddle-instructions` background is updated to name the reader.
- **Commit messages.** There are no `Pattern-Departure:`, `Loosened-Check:` or `Root-Cause:` trailers, and none are needed. The first commit's claims (three render points, Bolt sync commits it) match the diff.
- **Declared PATTERN changes.** The directive declares none, so there is nothing to land.

**Findings**

- **F1.** LOW, class `consistency`, `internal/heddlecli/verbs.go:666`. The `saveLocked` doc comment says the Bolt write lock "also covers the overview it renders". The function now also renders `ORCH.md` under that lock (diff 004, lines 63–65), so the comment understates what it covers. Evidence: grep hit at `verbs.go:666`.

**Tool calls**

1. Grepped the replayer, hubreconcile tests, `saveLocked` and `pattern/` for overview and claim references, to find the tests and rule docs that read the changed outputs. The manifest named those test files but had not read them.
2. Grepped `engineterms_test.go` for the scan's case handling, to check that the new allowlist keys match real declarations. The manifest held only the diff lines.

I created no throwaway repositories.
