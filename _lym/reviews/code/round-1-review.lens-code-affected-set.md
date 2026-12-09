```yaml
lens: code-affected-set
outcome: reported
```

Lens code-affected-set: what the diff's changes force outside the lines it touches. I found three LOW findings and nothing at MEDIUM or above.

**Per change, the set found and whether it is covered:**

1. **`orchRulesSlug` renamed to `repo-orch-rules`, with `legacyOrchRulesSlug` added** (`internal/orchcli/rules.go`).
   - Readers: `writeOrchRules` (envelope `slug`), `applyOrchRules`, the `--help` Long text, `doc.go`, `rules_test.go`, `rules_integration_test.go:44-65` (uses the constant, so it follows), and `contracts/orchrole/role-findings.md:33`.
   - A grep over `.go`, `.md` and `.json` finds no other Go or stencil reader of `orch-rules`. Only `docs/research` measurement tables mention it, and those are exempt as measurement reports. The orch prompt renders by target, not by slug.
   - Covered.
2. **`role-findings.md` gains "They hold only what holds for this repository alone".**
   - Neighbours: `role-findings.md:21-24` (lym-bug workarounds go "in the orch rules … when only orchs apply it") and `orch-role.md:430-435` ("this repository's durable orch-only rules go in the orch rules").
   - Mostly covered. One soft tension, finding 2 below.
3. **Orch role additions** (`orch-role.md`, `role-run-calls.md`).
   - Overlaps checked: `orch-role.md:269-274` (land_notice), `:292-295` (adopt), `:307-314` (board section), `:352-355` (benches), working rules; `role-run-calls.md:72-84`.
   - No duplicates in the role. The orch note (`orch-role.md:437`) and creel cross-hub mail (`orch-role.md:414-421`) were already shipped, so not re-adding them is consistent.
   - Covered.
4. **"`motif` is the recipe the board policy names…"** (`orch-role.md:85`).
   - The board policy's Recipes section now carries the motif threshold.
   - Consistent with `role-triage.md:43` (motif for a note that needs a Discussion) and `autonomy-kind-triage.md`.
   - Covered.
5. **`board-policy.md` cut.** Every dropped rule has another carrier:
   - Release payload and `set-deps`: `ly:board` SKILL.md:21 and :53.
   - Labels: SKILL.md:60-71.
   - Empty `recipe` defaults: SKILL.md:72-73.
   - Sketch and raddle mechanics: SKILL.md:75-77 and :134-148.
   - Draft offer under full: `autonomy-kind-draft-offer.md`.
   - Orch bundling of handed-on notes: `autonomy-kind-triage.md`.
   - Sketch promote: `autonomy-kind-notice.md:5-11`.
   - Notes that wait outside lym stay notes: `beam-template-triage-agent.md:49`.
   - Triage below full: `role-triage.md`.
   - The policy's other readers still agree with the new text: `role-triage.md:44` (`light` for one note, `solid` for a bundle), `role-triage.md:58` (release only on a go-ahead naming it) and `beam-template-intake.md:31`.
   - `store_test.go:206` asserts only "## What it covers", which is kept.
   - The rendered `.claude/skills/board-policy/SKILL.md` is untracked, so its stale text is no finding.
   - `heddleengine/doc.go:49` stays accurate.
   - Covered, apart from finding 1.
6. **`lym-plan-edits-before-gate` text in `shipped.json`.**
   - Readers: the rendered `CLAUDE.local.md` and `AGENTS.override.md` (both untracked) and `store_test`/`render_test`. No test asserts the old sentence.
   - `lym-batching` renders first (order 10 against 20) into the same `agents-file` target, so "the rules on batching" points at text the same agents load.
   - Covered.
7. **Darn make-change fragments, both edited the same way.**
   - Neighbours: `markers_test.go:70-71` checks markers only, and the grep finds no other stencil that tells the writer to name an after-measurement note in the design decisions.
   - The board policy's matching sentence ("Its after measurement is a note of its own…") is dropped in the same diff.
   - Covered.
8. **Commit messages against the diff.** All four messages match their hunks, and none carries a `Pattern-Departure`, `Loosened-Check` or `Root-Cause` trailer, so there is nothing to judge there. No PATTERN changes are declared.

**Findings:**

1. **LOW · consistency** · `internal/heddleengine/board-policy.md:4`
   - The Goal says the policy's autonomy pointer should name the stencils under `contracts/stencils/autonomy/`. The diff writes "its autonomy mail gives it" instead.
   - The mail is rendered from those stencils, so the line is true for the orch. But the line names no place a non-orch reader of the policy could find the rules.
   - The focus directive asks for this exact naming.
   - Evidence: the diff `003-internal-heddleengine.diff:9` against the decision record's Goal (`decision-record.md:31`).
2. **LOW · consistency** · `contracts/orchrole/role-findings.md:21-24` against `:34-35`
   - The new line says the repository's orch rules hold "only what holds for this repository alone".
   - The unchanged lines above still send a lym-bug workaround "in the orch rules through `lym orch rules` when only orchs apply it". That workaround is about lym, not about this repository.
   - A reader gets two placement rules for the same case. The new line could exempt a temporary workaround, or the older lines could name it as the exception.
   - Evidence: `role-findings.md` as read in full.
3. **LOW · consistency** · `internal/orchcli/rules.go:41-54` (the `--help` Long text)
   - The new paragraph says a new entry takes the legacy entry's render order.
   - The closing paragraph, unchanged, still says flatly "A new entry takes render order %d".
   - So the help states two different orders for a new entry. The closing sentence could add "else" or "when no legacy entry exists".
   - Evidence: `rules.go` lines 44-45 and 52-54, as read in full.

**Tool calls:**
1. A grep across the repo, all file types, for leftover `orch-rules` references and the removed phrases. The manifest's grep was limited to `.go`, `.md` and `.json`.
2. `git ls-files` for the rendered files, `heddleengine/doc.go:40-60`, tests that name the board policy or the darn fragments, references to the board policy in the role and stencils, and after-measurement wording. None of these were in the manifest.
3. The board-policy and darn-fragment assertions in `render_test`, `store_test`, `markers_test` and `wiring_darn_test`, plus `role-triage.md:35-62`, to check whether tests or the triage role depend on the cut text.
4. A grep of the autonomy stencils and `role-triage.md` for the dropped bench, Sketch and outside-lym rules, to find their remaining carrier.
5. A grep for "credential" and "outside lym" across the stencils, to find where the outside-lym wait rule now lives.
6. `beam-template-triage-agent.md:49`, to confirm it carries that rule.

I created no throwaway repositories.
