```yaml
lens: leanness
outcome: reported
```

Task: review the decision record and support log through the leanness lens, looking for content to move or cut.

Findings:

1. LOW — `## Notes for the plan writer`: all three bullets repeat what `relevant.md` already says (counters.go parses per-test events, tierrun.go holds the verdict assembly, farmattempt.go builds the same counter caller-side). The spec makes `relevant.md` the plan writer's code head start and puts "the list of code the writer read" there, never in the record. Fix: cut the section. D4's slowest-test source and D2's counter citation already carry the requirement.

2. LOW — `## Constraints`, the `chase-idle-gate-overrun` bullet: this is naming deliberation, not a constraint the plan writer acts on. D1 already fixes the key names (`package_budget_sec`, `package_budget_exempt`). Fix: move it to the support log's Rejected alternatives or Interview.

3. LOW — `## Constraints`, the `PATTERN-gate-farm` and `PATTERN-gate-slot` bullets restate D3's mechanism ("routed like any tier run… inside the same gate call"). Keep them only if they add a bound D3 lacks. The slot one does add "adds no slot holder", so keep it. Fold the farm one into D3 or cut it.

4. LOW — `## Auto-mode assumptions` repeats rules the Decisions already state:
   - 60 s for every package, already in D1/D2.
   - Lower of two measurements, already in D3.
   - Five slowest tests, already in D4.
   - Exemption as a ceiling, already in D1.

   Only "no per-host speed scale" is not stated elsewhere in the record. Fix: keep that bullet, or move it into D3's rationale, and cut the rest. The support log's ledger already records each pick.

5. LOW — D3's Rationale and D1's Rationale sentences on a task session's write being refused overlap with Constraints' `PATTERN-config-layers` bullet ("the run writes no hub-wide config"). Say it once, in D1.

6. LOW — `## Scope` In-list restates D1 to D5 item by item: the keys, the re-run, the slowest tests, the findings and the report lines. Scope could be the Out-list plus one line naming the check. The duplication is mild, because the section is required.

7. MEDIUM — D6 and `## Open risks` bullet 1 overlap: both say the orch seeds from the records after the running tasks land. Open risks bullet 2, on the fabric tasks running under a tight ceiling, is a real risk. Bullet 1 is D6's own timing instruction. Fix: fold "seed after `cut-slow-test-packages` and `finalize-tier2-no-cache` land, or from the newest records" into D6 and drop it from Open risks. As a risk it names other runs, so the Discussion-Review perch would raise it to the parent needlessly.

8. LOW (other) — the Acceptance-criteria bullet `D6: Review: …` opens with the id rather than `Review:`. The spec says a prose criterion "opens its bullet with `Review:`". Fix: reorder to `Review: (D6) …`, keeping `D6` as a whole word.

9. LOW (other, process) — this lens was spawned alone. The procedure requires all six lenses in one message, so `lym shuttle await-forks` must not be read as "all lenses done" while the other five were never spawned.

Calls made: none.
