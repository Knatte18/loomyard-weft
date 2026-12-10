```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens. Map each change in the diff to the goal point that asks for it, and each goal point to the changes that build it.

**Decisions.** The answer key is the decision record alone, and it has no `Added after Discussion` entries. The goal points under `## Goal` are:
- **G1:** count per section how often orchs acted on it, and commit a short report under `docs/research/`.
- **G2a:** keep in the main file what most sessions need.
- **G2b:** move rare-event text to side files, and list each one in the main file with the event that triggers it.
- **G2c:** cut passages that repeat a skill the orch loads or another passage of the role.
- **G2d:** cut a rule only when it is obsolete or stated elsewhere the orch loads, and never cut a go-ahead, release, autonomy-mail or knock-off rule.
- **G3:** the change description lists each rule moved, with where it went, and each rule cut, with why.
- **G4:** the role's tests keep passing, and any test or doc naming a moved section is updated.

**Per change:**
- **C1** traces to G1. It adds the study `report.md`, `count_sections.py` beside it, and the `docs/research/README.md` index entry. The script and index entry are forced by the report.
- **C2** traces to G2b. It adds five new `role-*.md` files, the embeds and `OnDemand` keys in `orchrole.go`, new sections in `role-run-calls.md` and `role-beams.md` with their leading comments, and new side-file list lines plus the edited `role-run-calls.md` and `role-beams.md` lines. The `orchrole.go` edits are forced by the new files.
- **C3** traces to G2c and G2d. It cuts repeats of the board skills: draft status, queue order, recipe and motif text, project field, `parked` operator-word, unheld-entry body, `land_notice` default, "Dobby starts", orch-rules placement, the move-parent pointer, and "sent whatever `land_notice` reads" on two bullets.
- **C4** traces to G2 ("make the main file far shorter"). It condenses wording with no rule change: the run loop item 1 pair and Code-Review lines, the board intro, the Messaging mail-arrival paragraph, the promote payload turned into prose, and the role's leading comment line.
- **C5** traces to G3 through `_lym/landing/summary.md`. That file is not in the diff, but G3 is checked against it.
- **C6** traces to G4. There are no test or doc edits: `prompt_test.go:177,307` iterate `orchrole.OnDemand`, so no edit is forced, and no doc names a moved heading.

**Per decision:**
- **G1:** built by C1.
- **G2a:** built by C2, C3 and C4 together.
- **G2b:** built by C2.
- **G2c:** built by C3.
- **G2d:** built by C3, but violated (finding F1).
- **G3:** built by C5.
- **G4:** built by C6, with nothing to edit.

## Findings

**F1**
- **Severity:** BLOCKING
- **Class:** scope
- **Location:** `contracts/orchrole/orch-role.md`, run loop item 1 (diff 001 lines 40-42) and The board section (diff 001 line 200).
- **Summary:** the diff cuts three rules on how a release and the operator's go-ahead work, which G2d forbids whether or not the rules are stated elsewhere. The three cut lines are:
  - "a new task is `draft` until then" (how a release works);
  - "Released tasks start in queue order; move one with `lym board queue` only on the operator's word" (release order, gated on the operator's word);
  - "Never set or lift `parked` without the operator's word" (an operator go-ahead rule).
- **Evidence:**
  - The goal's absolute bar is `decision-record.md:26-27`: cut only when obsolete or stated elsewhere, and "never cut a rule on how the operator's go-ahead, a release, autonomy mail or a knock-off works".
  - `summary.md:45,46,50` justifies all three cuts with "`ly:board` says it". `plugins/ly/skills/board/SKILL.md:34,56,204,213` does state them, but the bar holds even so.
  - `summary.md:57` claims "No rule on the operator's go-ahead, a release … was cut", which these three cuts contradict.
- **Fix:** restore the three lines, or a one-line equivalent of each, in the main file. Then correct `summary.md`'s cut table and its line 57.

No other change lacks a decision, and no other decision is left unbuilt.

Tool calls: none. Throwaway repositories created: none.
