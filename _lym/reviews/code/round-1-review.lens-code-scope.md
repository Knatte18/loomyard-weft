```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens. Trace each change in the diff to the Goal point that asks for it, and each Goal point to the changes that build it.

## Per change → decision

1. **`contracts/orchrole/orch-role.md` additions** (project membership via `lym board get`, fast lane, `land_notice` for "when X lands, do Y", paused adopted runs, `lym fabric add` bench worktrees, no hand edits of lym-managed files, background `decision add`/`circling`/`resume`). Traces to Goal, Orch rules, bullet 1.
2. **`contracts/orchrole/role-run-calls.md` hard-cap settle under full autonomy.** Traces to Goal, Orch rules, bullet 1.
3. **`orch-role.md:85-86`, motif line ("recipe the board policy names" in place of "tapestry-sized note").** Forced by Goal, Board policy, bullet 2: the board policy's motif threshold replaces "tapestry-sized work", so this copy would go stale.
4. **`contracts/orchrole/role-findings.md`.** The slug change is forced by Goal, Orch rules, bullet 2. The added "hold only what holds for this repository alone…" also traces to bullet 2, which names what `repo-orch-rules` holds.
5. **`internal/orchcli/rules.go`, `doc.go`, `rules_test.go`** (new slug, legacy entry renders until the next write, which takes it over). Traces to Goal, Orch rules, bullet 2: `orchRulesSlug` moves, and a hub with `orch-rules` keeps working.
6. **`internal/heddleengine/board-policy.md`:**
   - Autonomy exceptions dropped, and "its autonomy mail gives it" added in place of "per its autonomy file". Traces to Board policy, bullet 1.
   - Mechanics the `ly:board` skill holds are dropped: labels, `set-deps`, the empty `recipe`, the release payload, Sketch and promote mechanics. Traces to Board policy, bullet 1.
   - Duplicate lines merged: go-ahead, "set before run starts", ladder profile. Traces to Board policy, bullet 1 ("each rule once").
   - New `## Recipes` motif threshold. Traces to Board policy, bullet 2.
   - New `## Profiles` with all eight profiles, no model or bound ("Sonnet" removed). Traces to Board policy, bullet 3.
   - "A body … must work without the hub's config" and "Read the change's size in the code before choosing a profile" moved from the repository's `orch-rules` text. Traces to Aim ("move every heddle rule … to its place"): both hold for every hub, and the `board-policy` carrier is where the placement rules put them.
   - "Its after measurement is a note of its own…" dropped. Traces to Small overlaps, bullet 2, the same rule's copy in the board policy.
7. **`internal/heddleengine/shipped.json`, `lym-plan-edits-before-gate` step 1.** Traces to Small overlaps, bullet 1.
8. **`darn-fragment-make-change.md` and `darn-fragment-make-change-gated.md`.** Trace to Small overlaps, bullet 2. The gated fragment holds the same text, so the edit is forced.

No change lacks a trace. The range has no `Pattern-Departure:` trailers.

## Per decision → changes

- **Aim (each rule once, in its place):** changes 1–8. The heddle-entry half is not built; see the finding below.
- **Orch rules, bullet 1 (hub-wide rules into the orch role):** changes 1 and 2. "The orch note" and "hub-to-hub mail through creel" are already in the role (`orch-role.md:437-438`, `orch-role.md:414-421`), so nothing needed adding.
- **Orch rules, bullet 2 (`repo-orch-rules`):**
  - The code half is built by changes 4 and 5.
  - Writing the entry's repository-only text is not built: no `repo-orch-rules` entry exists (`lym heddle list`), and `orch-rules` still holds the hub-wide rules.
- **Orch rules, bullet 3 (`operator-rules` added; `orch-operator-rules` and `operator-profile` removed):** none. `lym heddle list` still shows `orch-operator-rules` (order 1010) and `operator-profile` (order 1020), and shows no `operator-rules` entry.
- **Orch rules, bullet 4 (drop rules a shipped text already gives):** none in the store. "Release only on go-ahead" and "intake only when asked" still sit in `orch-operator-rules`.
- **Board policy, bullet 1:** change 6. It drops the exceptions together with the broken reference, and does not name `contracts/stencils/autonomy/`.
- **Board policy, bullet 2:**
  - The motif threshold is built by changes 3 and 6.
  - "The repository entry `motif-threshold` and the copies in the orch entries are removed" is not built: `motif-threshold` (repository, order 10) and the "Motif only for work that splits" passage in `orch-operator-rules` are still there.
- **Board policy, bullet 3:** change 6.
- **Small overlaps, bullet 1:** change 7.
- **Small overlaps, bullet 2:** change 8, plus the board-policy copy in change 6.

## Findings

1. **MEDIUM, decision. Location: `_lym/landing/summary.md`, `## Design decisions`, first bullet.** Four Goal points are left undone and deferred to "after landing", with no actor and no board note named:
   - the `repo-orch-rules` text;
   - the `operator-rules` entry;
   - removal of `orch-operator-rules`, `operator-profile` and `motif-threshold`;
   - the dropped shipped-duplicate rules.

   **Effect:** until someone applies them, each rule this diff ships into the role and board policy renders twice.
   - The board-policy skill renders `motif-threshold` beside the new `## Recipes` rule.
   - The orch prompt renders `orch-rules` and `orch-operator-rules` beside the new role text.

   This contradicts the Aim's "each stands once".

   **Evidence:**
   - Goal, Orch rules, bullets 2–4 and Board policy, bullet 2 (`_lym/discussion/decision-record.md:16-24`, `:35`).
   - `lym heddle list` output, which shows `motif-threshold`, `orch-rules`, `orch-operator-rules` and `operator-profile`, and no `operator-rules` or `repo-orch-rules`.

   **Why the fixer can't settle it:** the reason for deferring is sound, because removing the entries before the new binary is installed would drop the rules from the orch. But the heddle store is outside the committed diff, and applying the entries after landing is outside the fixer's reach.

   **Fix:** the fixer leaves the code as it is and defers this to the run's parent. The parent either rules that the deferral is accepted or files a board note naming the post-landing heddle writes.

No throwaway repositories created. No tool calls made.
