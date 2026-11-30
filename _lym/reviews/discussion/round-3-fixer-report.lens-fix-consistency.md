```yaml
lens: fix-consistency
outcome: reported
```

Task: check whether the round-3 fix set agrees with the decision record's other sections, criteria and cross-references.

**1. LOW: D4 itself was not updated for batten runs.**
- **Changed text:** D5's new paragraph says "D4 reads the batten run's own arbiter directory, `shedrun.ArbiterDir` over the prime and the slug".
- **Problem:** D4's own text and its acceptance row still describe only the task pair's arbiter attempt and driver lock ("no driver holds the run's driver lock"). No D4 acceptance row covers a batten run's arbiter attempt.
- **Evidence:** D4 still reads as it did in the record the fixer loaded. The D4 bullet in the acceptance criteria was left unchanged.

**2. LOW: the D13 auto-mode assumption still names only the outsider-author check.**
- **Changed text:** D13 now also leaves a note for the operator when it carries D15's provenance mark. A note whose per-issue author read fails stays owed.
- **Problem:** The D13 line under "Auto-mode assumptions" still reads "leaves notes carrying an outsider's issue or comment to the operator". It does not mention the provenance mark.

**3. LOW: the parent's added entry is narrower than the D15 rule that replaces it.**
- **Changed text:** D15 now refuses an import into a task or a project.
- **Problem:** The "Added after Discussion" entry still says the guard refuses an import "whose into names an entry of kind task". The two do not contradict each other, since D15 covers more. A reader will still see two different statements of the same rule.
- **Note:** that entry is the parent's record, so pointing out the difference may be all that can be done.

I found no other disagreement. The new D2 tackler order agrees with the D3 tackler acceptance case. The D9 cover rewrite agrees with the Scope Out line, the Constraints line, the D9 auto-mode assumption, D7's notice fallback and the D1/D9 acceptance rows. The D15 allowlist agrees with D10's outcomes, D14's merge bundle and D13's mark handling.

Tool calls:
- grep of `internal/boardcli/intake.go` for board writes in `intakeClose`, to check that D15's allowlist does not refuse `lym board intake close`. My context held only the file's opening lines; `intakeClose` makes no board write.
