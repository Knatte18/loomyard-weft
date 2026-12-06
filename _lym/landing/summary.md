# Faster loomcli tests: pure decisions and flows on shared hubs

`internal/loomcli`'s tests spent most of their time building hubs and tmux servers per case.
This change moves the decisions those tests pinned into pure functions with tier0 table rows.
It runs the real-git and real-tmux cases as a few broad flows, each on one shared hub copy.

## What changed

- **New package `internal/loomcore`.**
  It holds `lym loom` verbs' decisions as functions from plain facts, imports only the standard library and does no I/O.
  It holds the stored-record start gate, the disagreeing-seed refusal, a peer's recipe and status row,
  a beam's member pairs and decision receivers, the oldest held records commit and the replaced decision record.
  `loomcli` reads the hub, fills the facts and acts on the result.
- **Decisions of other packages stay in those packages, made pure there:**
  - `internal/landingshed`: the finalize queue's action on an outcome, whether a run leads a batch,
    how a built chain marks its runs, the step after a bisection, the records a landed prefix holds,
    and the wording of a refused merge of the task's own work (`HeadAheadWording`).
  - `internal/runpusher`: the parent step's choice of tip to push and its refusals (`decideParentPush`, `parentOwnedRefusal`).
  Each has tier0 rows in its own package; the methods that did the I/O call the pure functions, behaviour unchanged.
- **tier1 flows.**
  The finalize queue, parent push, local landing, ahead-await, parked goto, landing seams, record history
  and pre-bootstrap tests run their real-git cases as sequential steps on one hub copy per flow.
  Before, each case had a copy of its own.
  The 16-pair leave-out hub is gone; its causes are `landingshed`'s member rows.
- **In-process verbs.**
  The pre-bootstrap and stored-record tests drive the loom verbs in process through `clihelp.ExecuteIn`.
  One `lym` subprocess is kept, for the resume whose warning only a real process shows ahead of its refusal.
- **tier2 flows.**
  The provider-free tier2 scenarios run as parallel subtests, one pair each, on one hub copy and its one tmux server.
  The parked reed-down and parked resume checks share one hub.
  The origin-record self-heal and the resume refusal with no live driver need no pane and moved to tier1.
- **tier0 fixture.**
  `hubLocation` copies stencils seeded once per test binary instead of reconciling them per call,
  and the wiring tests wire one hub per config shape.

## Design decisions

- Decisions take facts structs the deciding package declares, never fakes of another module's seams,
  so no test stands in for a repository module.
- `loomcore` repeats no other package's constant: a caller passes in names such as the default and project recipe.
- Weaker or dropped checks, each named in its commit's `Loosened-Check` trailer:
  - The resume refusal at tier1 reads reed's state file absent instead of asking a tmux server for the session.
  - The local landing flow's `PushNow` flag on the landing key is already set by an earlier landing.
  - "A fast-forward conflicting with the leader builds no chain" is no longer asserted over a live hub.
  - The budget-only bisection and the memory-pressure stops are pinned by `judgeBatchGate` and `stepAfterBisection` rows,
    not over a live hub.
- The wait, halt and owed-parent cases of the parent push state stay as live steps in the local landing flow,
  since no pure `landingshed` row pins them yet.

## Times

Each figure is the package time on go's `ok` line, from `lym gate test --wait --no-carry --host local --tier <n> ./internal/loomcli -- -count=1 -v`.
The machine has 12 threads; load is the one-minute `/proc/loadavg` at the call's start.
The tier1 run covers tiers 0 and 1, and the tier2 run covers tiers 0 to 2.

| Run | Before (base `86523fd83`) | After |
|---|---|---|
| tier0 | 11.5 s (load 38.5) | 2.5 s (load 16.9) |
| tier1, first | 47.9 s (load 40.5) | 30.9 s (load 18.7) |
| tier1, second | 110.1 s (load 31.4) | 49.3 s (load 14.9) |
| tier2, first | 78.2 s (load 40.4) | 53.2 s (load 18.7) |
| tier2, second | 140.0 s (load 32.7) | 47.6 s (load 20.4) |

- The after runs ran under about half the load of the before runs, so part of the drop is load.
- The targets of 15 s at tier1 and 30 s at tier2 are not met.
- The longest tests now are the sequential flows:
  `TestParentPush_PlainRunsOnThePrime` (about 40 s) and the finalize queue flows (21 to 37 s each).
  The finalize flows add a pair per phase, each with a board push.
  The done-write scenarios of the parent push spend 7 to 9 s in git's remote retries.

## Merge danger

**Door:** two-way
**Blast radius:** landing
