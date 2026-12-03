```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens. Map the diff's changes to the Goal points of the decision record. The record has no `Added after Discussion` entries.

**Decisions (Goal points of the board entry)**
- G1: under `full`, the orch promotes and releases every note it can build on its own, enhancements, research notes and draft tasks alike, not only triaged bug notes.
  - Built by C2 and C3. Partly unbuilt: see F1 and F2.
- G2: tasks are darn bundles chained by `depends_on`.
  - Built by C3.
- G3: only a note that waits on something outside lym is left waiting.
  - Built by C3. C3 also adds exclusions the entry does not name: see F1, F2 and F3.
- G4: each release is reported afterwards.
  - Built by C3, through its `[operator] released` line.
- G5: change the Full autonomy section and the role's "making any other task stays the operator's call".
  - Built by C2.

**Changes**
- C1: `role-autonomy.md:48`, the severe class 2 wording now refers to "the tasks Full autonomy makes from notes". Forced by C2/C3, since the old reference to triage alone went stale.
- C2: `role-autonomy.md:146-150`, the Full autonomy opening paragraph. It states the release rule once and narrows the reservation to motif tasks, projects and raddle splits. Traces to G1 and G5.
- C3: `role-autonomy.md:177-213`, the new section "Releasing every other note". Traces to G1, G2, G3 and G4.
- C4: `board-policy.md:27` and `:34-39`, the Notes exception and the Tasks rule. Forced: a rule document that C2/C3 made stale.
- C5: `glossary.md:11`, the entry for a task. Forced: a rule document that C2/C3 made stale.

No change traces to no decision. No commit carries a `Pattern-Departure:` trailer.

**Findings**

F1 — MEDIUM, scope.
- Location: `contracts/orchrole/role-autonomy.md:206-208`.
- Summary: a draft task in a project is never released under `full`. Its release "stays the operator's call", but the Goal asks for draft tasks to be released alike, and lets only a note that waits on something outside lym wait.
- Evidence: decision-record.md:13-14 ("enhancements, research notes and draft tasks alike … leaving only a note that waits on something outside lym") against role-autonomy.md:208.

F2 — MEDIUM, scope.
- Location: `contracts/orchrole/role-autonomy.md:179-182`.
- Summary: some bug notes have no path to release under `full`.
  - The new section excludes every note labelled `bug`.
  - Triage only takes notes the `[dobby triage]` line lists.
  - The dobby's held set ("bug notes the dobby never lists, which stay the operator's") therefore never gets released.
  - A lone bug note that is not due waits indefinitely.
  - The Goal asks for every buildable note, not only triaged bug notes.
- Evidence: decision-record.md:12 ("not only triaged bug notes"), role-autonomy.md:182, role-autonomy.md:164, triage.go:82-83 (Held) and triage.go:187.

F3 — LOW, scope.
- Location: `contracts/orchrole/role-autonomy.md:192-193`.
- Summary: a note "whose work needs a Discussion with the operator or splits into several tasks" is left for the operator. That is an exclusion beyond the Goal's single "waits on something outside lym" exception. It is defensible as the narrower reading of "build on its own", but no record entry licenses it.
- Evidence: decision-record.md:14 against role-autonomy.md:192. The summary's Design decisions also calls it the narrower reading (summary.md:30-32).

Tool calls: none. I created no throwaway repositories.
