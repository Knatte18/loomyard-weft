# loom: re-align a plan written ahead once its dependencies land

In a run that planned ahead of unlanded dependencies, `Dependency-Await` merged the parent and was Done.
The run went on with an approved plan that was never checked against what the dependencies landed.
`Dependency-Await` now does that check and sends the run back through plan review when the plan has to change.
`Ahead-Await` behaves as before.

## What happens after the merge

1. **Drift re-capture.**
   With drift on, the baseline is captured again on the merged tip, so `Drift-Await` finds a capture matching HEAD.
   No recorded scope, or a scope of off or deferred, skips it, as does a passed capture already on that tip.
   `lym drift capture` and `lym drift defer` are admitted at a `Dependency-Await` capture halt.
2. **Plan gate** over the merged tree, with the snapshot exemption set aside.
3. **Ahead-align fixer.**
   One cold session reads what the merge brought in, the dependency snapshots, the task's record and plan, and the gate findings.
   It edits nothing and writes a report of proposed decision entries.
   Go parses the report and requires every gate finding to be covered by some entry.
   A report that fails is sent back to the session with what is wrong, within a bounded number of turns.
   If none passes, the run stops: `lym loom resume` runs the fixer again, or a goto to `Plan-Write` plans anew.
4. **Recording within a cap.**
   The new setting `tapestry.plan_ahead.realign_cap` (default 8, at least 1) bounds the plan cards the entries change,
   an entry naming no card counting as one.
   At or under it, every entry is recorded as a plan amendment under the label `ahead-align`.
   Over it, nothing is recorded and the run stops, naming the report.
5. **Routing.**
   - With a plan amendment record, the row reroutes through `on_reroute` to `Plan-Burler-Review`.
   - With a clean gate and no amendment, the row is Done.
   - With findings and no amendment, the run stops for its parent.

## Design decisions

- **The fixer proposes and Go records.**
  Entries go through the same checks, commit and notices as `lym loom decision add`.
  `--by ahead-align` is refused on the command line; only the row's in-process call may use it.
- **Its attempts are its own.**
  The fixer's turns are keyed on `Dependency-Await`, so it never spends `Parent-Align`'s.
- **The reroute skips `Plan-Write`.**
  The existing plan review carries the amendment into the cards.
  The board's plan-ahead mark stays set until the row's Done on re-entry, so no dependent snapshots the plan before it is re-approved.
- **The realigned mark is trusted only when borne out.**
  It must be in the committed plan-ahead record, and the amendment record must hold every title it names.
  Otherwise the fixer runs again.
- **The over-cap stop survives a crash.**
  The status is written after the row returns, so the record keeps the reason and the Stuck count the history should reach.
  The row returns the same Stuck until the history holds it.
  A resume after that, with no decision recorded, drops the report's proposals.
- **The stop on gate findings with no plan amendment does not offer a direct goto to `Plan-Burler-Review`.**
  That goto is refused until a newer amendment exists.
  The ways forward are to record decisions and resume, or to go to `Plan-Write`.

## To check by hand

- The over-cap Stuck being lost when a crash falls between the plan-ahead record's commit and the status write,
  in `showOverCap` and `realign` (`internal/loomshed/dependencyawait.go`) with the `StuckCount` seam (`internal/loomcli/aheadwiring.go`).
  Check that the count comparison closes that window, including when the history folds repeated Stucks.
- The fixer's prompt, `contracts/stencils/landing/landing-template-ahead-align.md`:
  the tests drive the session with a stand-in, so read the instructions as an agent would.

## Merge danger

**Door:** two-way
**Blast radius:** loom
