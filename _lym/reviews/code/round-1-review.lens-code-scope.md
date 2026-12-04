```yaml
lens: code-scope
outcome: reported
```

**Lens: code-scope. Each change below is mapped to the decision it builds, then each decision to its changes.**

**Per change (card in parentheses):**
- `stopclass` levels `off`/`halts`/`full`, `Levels()`, `ReadStampedLevel`; `beamsetting` constants derived from them; `dobbyengine.AutonomyLevel` made an alias; `orchengine.AutonomyLevel` and `orchcli.orchAutonomy` deleted with `TestOrchAutonomy_KeepsEachLevel`. → D1 (1).
- Toggle steps through `Levels()`; bar words `autonomy-halts`; the `reedengine` bar test and the four `tmuxrec` testdata recordings; `boardengine` shows autonomy as the raw level and drops `AutonomyFullText`; template, `README.md` and `orch-role.md` name the new levels. → D1 (1, 7). The testdata is forced by the bar-format change, so it is licensed.
- Config refusal of `true`, `false` and `unattended` naming the new level; `ReadState` alias read. → D2 (1).
- `ReinterpretAutonomyLevels`, `ReinterpretProfileAutonomyLevels`, `CarryAutonomyLevels`, `carryAutonomyLevels` in the `hubreconcile` walk, `renamedText` boolean matching, `configreg` registrations. → D2 (2).
- `stopclass/actions.go` (`Decide`, `RenderActions`, action rows). → D3 (3).
  - The rows `drift-judge`, `beam-drained` and `slack-operator-only` go beyond the D3 table. D4 licenses them: "a site whose action the table lacks gets a row", so they are forced.
- Sites asking the table:
  - `arbiterstop`, `loomcli` circling, Bouncer bound, `sheddriver` (including the unread-level plumbing in `battencli` and `loomcli`), `loomengine.ApplyAutonomy`, `autonomySettingLookup` moved to `autonomy.go`, pawl, `driftengine`, `slackcli`, `boardengine` intake row. → D4 (4, 5).
  - `dobbyengine/severe.go` `lymActs`, intake gate. → D4 (5).
  - Stencil and spec wording about `held` (`bouncer-*`, `loom-template-arbiter`, `shed-recipe-spec`). → forced by D4, covered by the `held` wording.
- Four triage keys in `beamsetting`, `dobbyengine` checks and template, the `boardengine` settings view and `hubgeom.BoardSettingKeys`, `landingshed` unnamed keys. → D6 (6).
  - The `landingshed` unnamed-keys change is a small unrequested edit. It is plausibly forced by the "per-task like `beam.autonomy`" rule, which `landingshed` already applies to `beam.autonomy`. I make it a LOW finding below.
- `orchengine/autonomytable.go`, `RenderRoleFile` fill, `role-autonomy.md` rewrite, `docs/overview.md` block and its test, `markers_test` row, `orchrole.go` embed. → D5 (7).
- `role-triage.md` and the `orch-role.md` pointer. → D9 (7, 8).
- `dobbytriage.go`, `TriageDeps`, `triage.go` rewrite, `NoteView`/`TriageState` reshaping, `runTriage`, `intakeStep` split. → D7, D8, D9 (8).
- `heddleengine/glossary.md` and `board-policy.md`. → D10 (7). `board-policy.md` goes beyond D10's glossary lines but follows from D9 and the motif-at-full entry, so it is forced.
- `PATTERN-autonomy-table.md`, the `PATTERN.md` row, `PATTERN-config-layers.md` and `PATTERN-leaf-packages.md` edits, `levelscan_enforcement_test.go`. → PATTERN changes (9).
- `cmd/lym/filelength_test.go` ratchet, lowered 1725 to 1706 to match the shorter `wiring.go`. Forced by `PATTERN-file-length`.

**Per decision:**
- D1: built.
- D2: built.
- D3: built (rows match D3 and the added entries; `motif-from-note` is split from `project-or-wide`).
- D4: built.
- D5: built. The `orchengine` import allow-list was widened for it.
- D6: built.
- D7: built.
- D8: built.
- D9: built.
- D10: built, with the `halts`, `settlement table` and `triage cadence` lines all present.
- Added entries (halts keeps run-level design calls; full makes motif tasks; queue moves stay the operator's): built. The rows are `operator`/`orch`/`orch`, `operator`/`operator`/`orch` and `operator` throughout respectively.

**Gaps and findings:**

- LOW, class `scope`, `internal/landingshed/finalize.go:968`. The four triage keys are added to `unnamedBeamKeys`, which no decision asks for. D6 only says the keys are read "like `beam.autonomy`". The change is small and consistent with how `beam.autonomy` is treated, so I judge it licensed by that analogy. Raise it only if the handler wants strict tracing. Fix: either keep it and note it in the change description, or revert.
- LOW, class `scope`, `internal/dobbyengine/triage.go` `advanceTriage`. D8 says an unreadable-chain note is "neither listed nor held". This is not clearly built for the first triage. At the first tick an unread-chain note is not held and is not in `last.Read`. Once it reads, it is fresh and listed even though it pre-existed. D8 says "at the first triage, every one" covered note is held, and an unread note is not yet covered. This is an edge ambiguity, not a clear miss.
- No decision is left unbuilt, and I found no unrequested scope beyond the LOW item above.

**Tool calls (1):**
- `cat` of the diffs `004`, `005`, `006`, `007`, `010`, `013`, `017` and `002`: these were not in my context, and I needed them to trace the spec, stencil, `battencli`, `boardcli`, `configsync` and `cmd/lym` hunks.

No throwaway repositories were created.
