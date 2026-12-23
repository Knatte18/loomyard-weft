```yaml
lens: leanness
outcome: reported
```

Task: leanness review of the decision record for `script-entries`: what to move or cut, plus anything else noticed.

**Findings**

1. **MEDIUM, D11 and Scope: `landing.deploy` staying is stated three times.**
   - Scope "Out" bars any change to it, D11 decides it stays, and an acceptance bullet asks that its tests pass unchanged.
   - Scope also contradicts D11. Scope bars "any change to `landing.deploy`", while D11 and its review bullet change its docs and the config template's text.
   - Fix: drop it from Scope "Out", or narrow that line to "the behaviour of". Keep D11.

2. **MEDIUM, Auto-mode assumptions: the section mostly repeats decisions.**
   - "Landings wait for every script" is D4, "any script may be used with it" is D2, "operator's alone to write" is D2, the 60 minutes and 7 days are D2 and D9, and the stop verb is D10.
   - The support log's Question ledger already marks most of these as auto-picks. The exceptions are the default timeout and the rule that any script may use `holds`.
   - Fix: reduce to one line naming the decisions that are self-made picks (D2, D4, D7, D9, D10), and add the two missing picks to the ledger.

3. **LOW, D12 rationale: narrative that changes nothing downstream.**
   - "The operator settled the word on 2026-12-23" is history from the board entry.
   - The second sentence, on `stopclass` also using "actions", carries a real disambiguation, so keep that one.

4. **LOW, Constraints: two bullets repeat decisions.**
   - "`internal/runproc` keeps no exit code, so the outcome must be in the runner's own record" supports D5, which already decides that. Fold the fact into D5's rationale.
   - "No production file outside `internal/stopclass` compares an autonomy level" restates `PATTERN-autonomy-table`, which binds every plan anyway. Cut it.

5. **LOW, Constraints and Notes: file-length facts are split.**
   - Constraints lists three files over the limit, and Notes says `internal/dobbyengine/loop.go` is close to it.
   - Fix: put them in one place, in Notes, since `PATTERN-file-length` already makes the limit binding.

6. **LOW, D2: "Whether an action holds back landings is the entry's own `holds` list and needs no setting."**
   - This answers a rejected alternative, `holds_landings`, which the support log already holds. D7 states the positive rule.
   - The entry lists this as a script setting that most scripts leave off, so the departure should be visible in D7's rationale. Move it there, do not only cut it.

7. **LOW, D4 rationale: three of its sentences are evidence, not reasons.**
   - "Hibernate already waits while the land lock is held" belongs in Constraints, beside the bullet that already cites `internal/hibernatecli/deps.go`.
   - The `tools/deploy` "exits 0" case is a needed fact, because it explains the second HEAD read. Keep it.

8. **LOW, Notes for the plan writer, last bullet: the operator's later setup.**
   - It repeats the last "Out" bullet of Scope and gives the plan writer nothing to build. The exact settings are useful to the operator, though.
   - Fix: put the settings in the `docs/overview.md` criterion as the worked example, and drop the note.

**Outside the lens**

9. **MEDIUM, D4 and D10: the bound on blocked landings is understated.**
   - D4 says a script blocks landings for at most `timeout_min` plus "the two waits".
   - The land lock is taken first and held during the unlimited wait for the parent lock. Every `Land` row therefore also waits for that time, and the pull has no stated bound.
   - Landings themselves are blocked only from the parent lock on, so the bound should name what it covers.

10. **MEDIUM, D7: "A hold found there frees the lock" is unstated for a batch leader.**
    - The leader leaves out held runs when it takes the batch, but the gate then runs for minutes before the prefix lands.
    - A hold written on a non-leader member during that gate is not covered: the second read is described only for the run's own landing.
    - Fix: say the read right before the move covers every member of the prefix, or state it as a bound.

11. **LOW, D1: "carries … `parked`", but no acceptance criterion or decision says who may park an action.**
    - Say that the existing park rule applies, or drop the field.

12. **LOW, D3 and D6: a parked or held-back action still holds its tasks.**
    - D7 lists draft, waiting, running and failed, but not parked. One added word settles it.

**Checked and left alone**
- No rejected alternative is argued under Decisions, apart from the one sentence in finding 6.
- The Bounds in D2, D4, D6, D7 and D10 are required by the spec.
- The step list in D4 is long, but its order is a requirement.
- The PATTERN bullets carry no detail that belongs in the background files.

**Tool calls:** none.
