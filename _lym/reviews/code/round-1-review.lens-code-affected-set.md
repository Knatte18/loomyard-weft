```yaml
lens: code-affected-set
outcome: reported
```

Lens: code-affected-set. For each change in the diff, I traced what else reads, asserts or describes it.

**Per change, the affected set and whether the diff covers it**

1. **`research` profile and `docs` without `report_dir`** (`internal/runprofile/template.yaml`, `runprofile.go`, `doc.go`).
   - Set: `TestLoad` and `TestTemplateDarnOnlyProfiles`, the profile lists and known-profile messages in `boardcli/verbs_test.go`, `docs/overview.md`, the board policy, the raddle stencil, and the hub reconcile follow described in `runprofile/doc.go:52-58`.
   - Not changed, on purpose: the old fixture `configsync/testdata/profiles-flat.yaml`.
   - Covered. A repo-wide search found no other text sending studies to `docs`.
   - `.claude/skills/board-policy/SKILL.md:50,64` still names `docs`, but it is untracked and rendered by heddle, so it is not in scope.
2. **Bench-pair guard moved from `docs` to `research`** (`fabriccli/roleguard.go` at `benchPairAdmitted` and `benchPairWayForward`).
   - Set: `roleguard_test.go` and `fabriccli/doc.go` are updated.
   - Not covered: the file header `roleguard.go:3`, the comment at `roleguard.go:338`, and `battenshed/doc.go:110` still say a "docs" run or bench.
3. **Retro task on `research`** (`retroengine.TaskProfile`).
   - Set: `retro_test.go`, `docs/overview.md:945`, and the retro stencil's report section.
   - Covered. The darn report passage reaches the retro writer through the profile's `report_dir`.
4. **Report passage with the preamble** (`darnengine/spec.go`, `darn-fragment-report.md`).
   - Set: the `spec_test.go` row, the stencil's header comment, the `darn-template-write.md` marker comment and `darnengine/doc.go`.
   - Covered.
5. **README preamble definition, the check and the PATTERN entry** (`docs/research/README.md`, `cmd/lym/researchpreamble_test.go`, `PATTERN.md`, `pattern/PATTERN-research-preamble.md`).
   - The declared PATTERN entry lands, word for word as the directive renders it.
   - The watch patterns cover the deepest listed report plus one level, `retroengine` and `scankit`.
   - Not covered: the README's "same outcome" rule disagrees with the data and the check (F1). The README's "outcome always has a value" is not what the check enforces (F2). The background file's wording is ambiguous (F3).
6. **Eight reworded index outcomes and 194 preambles.**
   - Listed and changed report sets are identical: 194 each, none listed but unchanged, none changed but unlisted.
   - Index outcome against preamble outcome: 8 of 194 differ, which is F1.
7. **Commit messages.** No `Pattern-Departure:`, `Loosened-Check:` or `Root-Cause:` trailers, and none needed.

**Findings**

- **F1. LOW, consistency.** Location: `docs/research/README.md:41`.
  - The new README says "Each study's entry in this index ends with the same outcome", but the diff itself writes six `superseded` preambles that differ from their index entries.
  - Each preamble reads "superseded by [link]; …" while its index entry reads "superseded; …".
  - The six: `codex-astra-solo-bench-2026-10-25`, `codex-astra-context-parity-bench-2026-10-27`, `codex-darn-writer-replay-neve-2026-11-15`, `plan-writer-audit-2026-10-24`, `task-runtime-before-after-2026-11-06` and `token-usage-by-role.md`.
  - `outside-review-2026-12-03.md` also differs, and that gap predates this diff.
  - `PATTERN-research-preamble` requires only that the index outcome opens with the status, so the README and the PATTERN entry state different rules.
  - Evidence: `README.md` diff lines 41-43; `pattern/PATTERN-research-preamble.md:14-15`; my comparison of each index `Outcome:` line with its folded preamble `outcome`.
  - Fix: make the six index outcomes match their preambles (add the successor link), or reword the README sentence to the rule the check applies.
- **F2. LOW, consistency.** Location: `docs/research/README.md:39`.
  - The README says "`status` and `outcome` always have a value", read against "A field the sources do not give is written `unknown`".
  - `researchPreambleProblems` (`cmd/lym/researchpreamble_test.go:143-147`) accepts `outcome: unknown` for an `acted-on` study.
  - `researchOutcomeDisagreement` also passes an index outcome of `unknown`, since it opens with no status word.
  - So the README states a rule the check does not apply, and `pattern/PATTERN-research-preamble.md` lists no Bound for it.
- **F3. NIT, consistency.** Location: `pattern/PATTERN-research-preamble.md:23`.
  - "a missing, unknown or malformed field" reads as if a field holding `unknown` fails.
  - The check means an extra key: `KnownFields`, test line 129. The `unknown` value is allowed (test lines 148, 151).
  - Fix: say "an extra".
- **F4. LOW, consistency.** Location: `internal/fabriccli/roleguard.go:3` and `:338`.
  - The file header ("a docs run's darn writer may add and remove its own bench pairs") and the comment at line 338 ("A darn writer on a docs run passes…") still name the `docs` run.
  - The guard now admits only `runprofile.ResearchProfile` (`roleguard.go:173`); the diff updated the comments at lines 163 and 224 but not these two.
- **F5. LOW, consistency.** Location: `internal/battenshed/doc.go:110`.
  - "The push first removes the bench pairs a docs bench's darn writer made" still names a docs bench.
  - Bench pairs now come only from `research` runs (`roleguard.go:173`).

**Tool calls**
1. Grep over `README.md`, `plugins`, `contracts`, `internal`, `cmd` and `docs` for leftover starting-profile, docs-profile and outcome-line wording. The manifest's search covered only profile phrasing, not the outcome-line rules or retro and darn package docs.
2. Script comparing each index `Outcome:` line with its report's folded preamble `outcome`. The manifest held only the six superseded preambles, not the agreement across all 194 reports.
3. Grep for "bench pair" wording in `contracts`, `plugins` and `internal`. The manifest's search did not cover bench-pair comments outside the diff's hunks.

No throwaway repositories created. I wrote only these two scratch files, under the task's own `.scratch/`: `.scratch/idx.tsv` and `.scratch/changed.txt`, plus `.scratch/listed.txt` from the parent's earlier step.
