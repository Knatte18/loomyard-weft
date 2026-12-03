```yaml
lens: fix-consistency
outcome: reported
```

Task: check the F1 change set (role-autonomy.md lines 179–185 and the summary bullet) for agreement with sibling text.

**MEDIUM — `_lym/landing/summary.md:9`.** The bullet "A new section, Releasing every other note, covers every note not labelled `bug`" is stale. The section now also takes a bug note past the triage wait that is still a note, and the rewritten bullet at lines 33–35 says so. The two bullets contradict each other. The summary's opening paragraph (line 3) is accurate and needs no change. Fix: reword line 9 to "covers every note you can build on your own, bug notes past the triage wait included".

**LOW — `contracts/orchrole/role-autonomy.md:146`.** It says "you make and release a task from every note you can build on your own". That agrees with the new line 180 and needs no edit. The intro at line 154 still says triage lists bug notes; that stays true.

No other cross-reference conflicts. `orch-role.md:478` only says where a bug is filed. Triage's "never take a note the line does not list" at line 174 is scoped to Triage and does not conflict with the other section.

Tool calls:
1. grep for "bug note" and "labelled `bug`" in `contracts/orchrole/` and the summary: to find twins of the changed wording, which my context lacked.
2. sed of summary lines 1–14 plus a grep in `role-autonomy.md`: to read the summary's opening bullets and the section's sibling lines, which my context lacked.

No throwaway repositories created.
