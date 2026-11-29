```yaml
lens: fix-way-forward
outcome: reported
```

Lens: fix-way-forward. I checked every way forward, refusal, row and test the fix introduced.

**Findings**

- **BLOCKING.** Changed text is D2's first bullet: "On entry it removes the plan-ahead record a former Ahead-Check wrote, whole, and clears B's plan-ahead mark", read with D2's yield bullet.
  The snapshot-wait bound cannot fire, and every yield pass deletes the record and clears `ahead_of`.
  Evidence: D2 has the row record "the time of its first such yield in the plan-ahead record and yields", and the dobby's next pass re-calls the row.
  Each re-call is a fresh entry of Ahead-Check, so the entry bullet removes the record that holds the first-yield time.
  `tapestry.plan_ahead.snapshot_wait_min` is therefore measured from a time that is re-set on every pass, which leaves F6's premise unresolved: B keeps yielding with no bound.
  The entry removal has to tell a goto or fresh entry apart from a yield re-call, for example by removing the record only when it holds a verdict or a park, merged or settled mark.

- **MEDIUM.** Changed text is D7's fixer-failure Stuck: "The row is then Stuck, with the way forward `lym loom resume`, which runs the fixer again, or a goto to Plan-Write."
  The goto does not escape the failure.
  Evidence: on a fixer failure D5 step 7 has not run, so the record is not marked merged.
  Plan-Write then still reads the snapshots and plans with D4's exemption on, over a tree that already holds A's landing.
  After Plan-Bouncer, Dependency-Await skips step 3 (merged tip set) and step 4 (a passed capture exists), finds the realigned mark unset, and runs the same fixer again.
  The over-cap Stuck avoids this because it marks the record merged before it stops; this Stuck does not.

- **MEDIUM.** Changed text is D5 step 1, "With no plan-ahead record, or one marked settled, the row … is Done", together with step 8's first branch, "the row marks the record settled and returns Reroute".
  A crash after the settled commit but before shed records the reroute makes a re-entry Done at step 1.
  The run then skips the Plan-Review ring while the plan amendment record still lists the pending entries, so it reaches Drift-Await and Webster with the amendment unreviewed.
  Step 1 should be Done only when the record is settled and no plan amendment record exists.

- **LOW.** Changed text is D5 step 8, "returns Reroute", and the D5 criterion "It returns Reroute to Plan-Burler-Review".
  No producer outcome is called Reroute: a producer returns Stuck with `Reroute` set (`internal/shedengine/producer.go:72-74`).
  `OutcomeReroute` is history-only (`producer.go:31-34`).
  The edge can be reached, but the text names the wrong mechanism for anyone implementing the criterion.

**Tool calls**

- I grepped `internal/shedengine/*.go` for Reroute and `internal/driftengine/doc.go` for defer.
  My context did not show how a producer requests the `on_reroute` edge, or whether `lym drift defer` is a way forward that works at a non-drift row.
