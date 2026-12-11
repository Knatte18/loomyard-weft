```yaml
lens: code-affected-set
outcome: reported
```

Lens: code-affected-set. I traced everything the diff's changed outputs, keys, messages and behaviours reach outside the lines it touches.

**Per change, the set found and whether it is covered**

1. **New `StepsWarning` field on `UpsertResult` and `PromoteResult`, and the joined `"warning"` key in the `lym board upsert` and `lym board promote` output** (`internal/boardcli/cli.go:294`, `:798`).
   - The CLI help for promote and upsert (`cli.go:237`, `:715`): updated.
   - `boardserve/write.go:134`, `:164`: covered. It throws the result away, which matches what the summary says.
   - `verbs_test.go:1062` (upsert `--record-file`: no warning key): unaffected. That path reports no `StepsWarning`.
   - `verbs_test.go:1081-1101` (`stepUpsertAndPromoteWarnOnChangedSketchBody`): still checks what it says. It uses `strings.Contains`, and the bodies "v1" and "v2" trigger no step.
   - `plugins/ly/skills/board/SKILL.md:140-144`: **not covered.** This is the agent-facing board skill, and it lists each case that adds a `warning` key to upsert and promote output. It still names only the record warning. The orch and operator file tasks through this skill, and the new warning is meant for them.
   - `contracts/orchrole/*`, `contracts/stencils/*`, `docs/overview.md`, `docs/getting-started.md`, `docs/skills.md`: none of them describes the upsert or promote `warning` key, so none needs a change.
   - `internal/boardcli/doc.go`: does not describe the `warning` key, so it needs no change.
2. **New check in `outsidesteps.go`, called from `UpsertTaskReporting` and `PromoteTo`.**
   - Other callers of `UpsertTaskReporting` get the new field without a signature change: `Board.UpsertTask` (board.go:281), which beamcli/deps.go, retrocli and loomcli/drivewiring.go call; and boardserve. Nothing else reads the field, so nothing breaks.
   - `UpsertTasksBatch`, `MergeTasks`, `FileFrontTask`, `fileRaddleEntry`, `UpsertTaskWithRecord` and `ImportIssue` do not run the check. The batch and merge help (`cli.go:818`, merge) correctly stays silent about a warning. Whether these paths should warn is scope and correctness, which the other lenses own.
3. **`doc.go` gains the section "Steps outside a run".** It documents the package only, with no rule for other code, so it is consistent with the `doc.go` rule in `PATTERN-code-conventions`.
4. **`outsidesteps.go` imports `shedrun.RecipeHardener`.** `shedrun` is already imported by board.go, store.go and other files, and `boardengine` is no leaf package in `PATTERN-leaf-packages`. Covered.
5. **Research preamble and index entry** (`docs/research/typescript-hub-trial.md:13-14`, `docs/research/README.md`): both updated in the same change and they agree, as `PATTERN-research-preamble` asks. The notes section of the report is left as it was. Covered.
6. **Commit messages** (3a241a6e, 714922d5): they carry no `Pattern-Departure:`, `Loosened-Check:` or `Root-Cause:` trailers, and the diff loosens no assertion, so nothing is owed.
7. **Declared PATTERN changes:** the directive declares none, and the diff touches no `PATTERN.md` or `pattern/` file. Covered.
8. **Stencil wording:** the diff changes no stencil.

**Findings**

- **MEDIUM**, class `consistency`, location `plugins/ly/skills/board/SKILL.md:140-144` (forced by `internal/boardcli/cli.go:294` and `:798`, and by `internal/boardengine/outsidesteps.go:130`). The board skill lists every case in which upsert and promote add a `warning` key, but it does not name the new steps warning. The agents who file tasks through the skill are not told what the warning means or what to do with it: move cloning a hub, writing hub-wide config and filing tasks or starting runs on another hub into the steps the operator or the hub orch takes before the run starts. Evidence: `SKILL.md:140-144` names only the `--record-file` record warning; `cli.go:294` and `:798` now join `StepsWarning` into that key.

**Tool calls**

1. grep for `"warning"` in boardcli non-test files and in board tests, and in `boardcli/doc.go`: to find the readers and docs of the envelope key, which the context lacked.
2. grep for Markdown docs, stencils and skills naming `board upsert` or `board promote`: to find documents describing the output, which the context lacked.
3. grep for warning and notice wording in the board skill and orch role docs, and for `warning` asserts in `verbs_test.go`: to narrow call 2 to the passages that describe the key.
4. Read of `verbs_test.go:1040-1104`: to check that the existing warning tests still check what they say.
5. grep for "warning" in `docs/` and the run-calls and discussion specs, and a print of `SKILL.md:130-150`: to confirm the docs say nothing about the key, and to read the skill passage word for word.

I created no throwaway repository.
