```yaml
lens: fix-proposal
outcome: reported
```

Task: fix-proposal lens, challenging the proposals the fixer applied as written (F1, F2, F3, F4, F6, F7, F8).

No findings.

Cases I built and could not break:
- **F1, empty slug for a batten run.** A live `<shortname>:arbiter` of another concurrent batten run in the prime session would hold this run's chase off. That errs toward no chase, the side the record asks for, and the reviewer already named it, so it is not a defect in the fix. A task run's arbiter lives in its own task worktree's session, so it cannot be miscounted here.
- **F2, a stamped halt surviving a failed read.** A stamped, orphaned attempt whose strand read fails now falls through to the orch-halt chase. That is the behaviour before this change set, which the record says stays unchanged. It adds no new chase.
- **F7, the key with repeats.** A stall recorded under the old key shape would be replaced once after an upgrade, giving at most one extra chase. Repeats only change across a transition, so a standing halt never changes key by itself.
- **F8 rows.** I checked the timing arithmetic against the probe model, where each pass runs 10 s after the advance, and found no problem. The fixer's own red-check also failed each new row under its breaks.
- **F3, F4, F6.** The F4 and F6 wording matches the code: the awake-time counting for the arbiter and unsettled stalls, and the start grace for the arbiter stall. The F3 tests touch only the production readers and fakes nothing.

Tool calls made: none; my context already held every changed file.
