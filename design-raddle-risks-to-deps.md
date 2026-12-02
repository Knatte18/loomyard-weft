# Raddle turns an open risk on an unlanded task into a dependency, and drops risks whose tasks landed

`raddle-risks-to-deps` · Note · enhancement, loom, stencil

## Seen (2026-12-02)

The operator adjusts every raddle proposal before approving it.
In the proposal for `test-package-time-budget`:

- An open risk named an unlanded task, `fabric-tests-flows`, that a part could fail, yet the part carried no `depends_on` on it; the orch had to ask for the edge.
- Two open risks named tasks that had already landed on main (`finalize-tier2-no-cache`, `gate-filter-report-fixes`).
  Raddle could not drop them: its risk-uncarried check fails on any record risk no part carries, so a settled risk stays until the record is replaced.

## Idea

- When an open risk names a task that is not landed and a part could break it or be broken by it, raddle puts that task in the part's `depends_on` itself.
- Raddle checks each risk's named tasks against the board and main; a risk whose tasks have all landed counts as settled.
  The risk-uncarried check passes a settled risk, and the proposal lists it apart, never as a part's open risk.
