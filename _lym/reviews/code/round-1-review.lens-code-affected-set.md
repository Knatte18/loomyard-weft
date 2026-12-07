```yaml
lens: code-affected-set
outcome: reported
```

Task: the code-affected-set lens. For each change in the diff, I listed what reads, calls, asserts or describes it, and whether the diff keeps that in line.

## Affected set per change

- **Rows `darn-from-triage`, `darn-from-note`, `motif-from-note` and `release-draft` now read `lym` at `full`, with new texts:**
  - Covered: `stopclass_test`, the `docs/overview.md` table block, `role-autonomy.md`, `role-triage.md`, `role-cold-agents.md`, and the Go readers `triage.go:84` and `:469`, `item.go:73` and `release.go:162`.
  - **Not covered:** `internal/heddleengine/board-policy.md:28-35`, the shipped `ly:board-policy` that `role-autonomy.md` still points to. It still tells the orch that under `full` it bundles every note and releases those tasks and every draft task. See F1.
  - **Not covered:** `internal/heddleengine/glossary.md:40`. Its "halts" entry ("the operator still makes and releases tasks from notes") is still true. Nothing in it is wrong.
- **`triage-agent-darn` widened to motif, and the triage agent's motif write:**
  - Covered: the `triageagent.go` writes table, the triage-agent stencil, `triageguard.go` with its test, and the overview.
  - **Not covered:** `internal/heddleengine/glossary.md:17` (see F3) and the `contracts/stencils/stencils.go:726` doc comment (see F4). Both still say darn tasks only, from a `[dobby triage]` line only.
- **Triage line wording changed from "release yourself" to "since lym releases":**
  - Covered: `intake_test.go` and `triageagent_test.go`.
  - **Not covered:** `contracts/stencils/autonomy/autonomy-kind-triage.md`. The diff now sends a `lym`-row triage item, sweep hand-ons included, to the orch frame. That stencil still tells the orch to bundle each group into one draft darn task. It never mentions motif drafts, and never says to set no `depends_on` or to skip a `Decision for <slug>:` note. See F2.
- **The tidy notice line ("…the report lists to the operator"):**
  - Covered: `tidy_test.go:309`. No doc or stencil quotes the old line.
- **The tidy stencil's `remove_notes` marker and `FillOptional`:**
  - Covered: the template comment, `TidyPrompt` and the `dobbyengine` doc.
- **`NoteView.Title`:**
  - Covered: `beamcli/dobbytriage.go` and the `dobbyintake_integration_test` fixture.
- **New `Swept` and `Sweep` keys on the dobby state record, and `Held` on the relay record:**
  - Covered: tolerant JSON written through `state`/`UpdateState`. No other reader.
- **New rows `tidy-remove-note` and `held-round-hold`:**
  - Covered: `actionOrder`, `stopclass_test` and the overview table.
- **`tendercli.HoldRun`:**
  - Covered: the `tendercli` doc. Its one caller is `beamcli/dobbyautonomy.go`.
- **Declared PATTERN changes:** the directive declares none, so there is nothing to check.
- **Commit trailers:** the range carries no `Pattern-Departure:` and no `Loosened-Check:` trailer. The triage-guard test swaps its motif refusal case for a raddle one, which the change asks for, so it is not a loosened check.

## Findings

**F1 — MEDIUM, consistency**
- Location: `internal/heddleengine/board-policy.md:28-35`
- Summary: the shipped `ly:board-policy` still says that under `full` the orch bundles every note into darn tasks, releases them and every draft task, and makes motif tasks itself. The reworded `role-autonomy.md` now says lym does this and the orch takes none of these steps. So the orch gets two contradicting instructions.
- Evidence: `board-policy.md:30-35` against the diff's `role-autonomy.md` lines 34-36.

**F2 — LOW, consistency**
- Location: `contracts/stencils/autonomy/autonomy-kind-triage.md:4`
- Summary: the diff now gives a `lym`-row triage item, sweep hand-ons included, the orch frame. Its rules still ask for darn tasks only. They never allow a motif draft, never say to set no `depends_on`, and never skip a `Decision for <slug>:` note. `role-triage.md` and `role-autonomy.md` now say all three.
- Evidence: `autonomy-kind-triage.md:1-5`, and the `instructionOf` change at `item.go` lines 304-313 of the diff.

**F3 — LOW, consistency**
- Location: `internal/heddleengine/glossary.md:17`
- Summary: the glossary still defines the triage agent as bundling a `[dobby triage]` line's notes into draft darn tasks only. It now also takes sweep lines and makes draft motif tasks.
- Evidence: `glossary.md:17`.

**F4 — NIT, consistency**
- Location: `contracts/stencils/stencils.go:725-726`
- Summary: the doc comment on `BeamTemplateTriageAgent` still says the session takes one `[dobby triage]` line and makes draft darn tasks. The template now also serves sweep lines and motif drafts.
- Evidence: `stencils.go:724-727`.

## Tool calls

1. A grep for readers of the changed rows, row texts, triage line, tidy line and the Releasing notes pass, which the manifest did not cover.
2. A grep for the `board-policy` heddle file and the tidy-removal docs, plus a read of the `stencils.go` comment. The manifest did not reach the heddle layer.
3. A read of `board-policy.md:20-40`, to quote the release lines found in call 2.

I created no throwaway repositories.
