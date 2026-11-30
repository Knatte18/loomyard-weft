# The stall chase's precedence: severe and slow kinds, covers that last while their stall stands, and the orch role's Chases section

`chase-precedence-ladder` · Task · feature, dobby, orch · draft

Decision record: [Sketch](decision-chase-precedence-ladder.md)

Depends on: [`chase-idle-gate-overrun`](design-chase-idle-gate-overrun.md), [`dobby-parked-runs`](design-dobby-parked-runs.md), [`plan-ahead-start`](design-plan-ahead-start.md)

Filed from the Sketch `full-autonomy-dobby-check`.

Takes: Every new stall kind from chase-arbiter-unsettled-halt (D4, D5) and chase-idle-gate-overrun (D6, D7, D8), with their stall records, chase lines, awake-time intervals and severe posts.
Delivers: D1's remaining steps: every new kind running on the dobby's probe tick under true and full and, across a dobby restart, never repeating a chase or a severe post. D9's remaining steps: each chase line naming the run, what is stuck, since when and its kind's action; the severe kinds (the three existing kinds, D4, D5, D7) and the slow kinds (D6, D8); a chase of a severe kind at a stop key, or at a row for a running run, covering every later stall at that key while it stands, and a slow kind's chase covering only slow kinds; covered stalls chased on their own interval once the cover ends; a covering stall held by a pause covering nothing once the pause lifts, with each never-chased covered stall chased from the lift as liftStall treats an unchased stall; a chased stall leaving the severe memory when it ends; the three existing kinds kept on wall-clock intervals; contracts/orchrole/role-autonomy.md's Chases section naming each new kind with its action. The tier0 test the D1, D9 criterion names.
Exports: No new symbol: the severe memory's kind class and cover rules over every stall kind.

The part changes these packages:

- internal/dobbyengine (about 470 changed lines)
- contracts/orchrole (about 30 changed lines)
