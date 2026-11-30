---
format: 5
approved: true
language: go
---

# Plan: Fabric core: pull, replay, bolt, reconcile, parent tips and warp forward move to the core; stencil reads leave fabric

Part 5 of the fabric git-free core chain.
It moves the rules of the pull, the hub pull, the records replay and its ended set, the Bolt pull, the reconcile sweep, the parent tips and fast-forward, the code-tip settle, the upstream run read, the seed-commit test and `HeadContains`' kept answer into `internal/fabriccore`.
It cuts `internal/shedengine` and `internal/shedrun` out of `codetipsettle.go`, `upstreamrun.go`, `replay.go` and `pull.go` through widened required seams, and moves `StencilSource` and `StencilBaseByStamp` to the new `internal/stencilsource` over fabric's new path-taking reads, cutting `internal/stencilstore`.
Each card shrinks the fabric tests it touches and moves the replay and pull tests that drive the board, the board kit or heddle to those modules.

## Card Index

1 — shed-status-bytes-test — pin, before the cut, the status file bytes a code-tip settle leaves, in shed's own tests
2 — stencil-source — move StencilSource and StencilBaseByStamp to internal/stencilsource and retarget their callers
3 — run-record-seams — widen the run-records paths and status codec seams with the fields the cut needs
4 — code-tip-settle-core — run the code-tip settle as a core flow and read the upstream run through the codec
5 — ended-and-finalize-rules — move the ended-set and Finalize rules into the core and read run records through the seams
6 — replay-classification — run the records replay as a core flow and move its board and heddle tests to their modules
7 — pull-verdicts — run the pull's weft and warp arms as one core flow
8 — bolt-and-hub-pull-verdicts — run the Bolt pull and the hub pull as core flows
9 — fast-forward-and-parent-tips — run the fast-forward and the parent-tips read as core flows
10 — head-answer-rule — move HeadContains' kept-answer rule into the core
11 — reconcile-verdicts — run the reconcile sweep as a core flow

## Shared Decisions

- **One shape of core rule.**
  Every verb this part moves runs as a core flow through `runRule`, as the parent's added entry "Plan keeps D2 and D3 rule shape for every verb" decides (D2, D3, D6):
  the code-tip settle (card 4), the records replay (card 6), the pull (card 7), the Bolt pull and the hub pull (card 8), the fast-forward and the parent-tips read (card 9) and the reconcile sweep (card 11).
  Each read today's code makes between two decisions is a field of a phase the rule asks for, read only when its answer asks (D2's further phases), so no verb starts more git processes than its current reads.
  Each effect is an action kind whose runner is today's code for it, through `destroy.go` where today's is (D4): a tag, a reset, a cherry-pick replay, a by-entry apply, a fast-forward, a junction removal.
  An action whose result the rule branches on ends its list (D3), and the runner keeps that result in the flow's facts, as the takeover flow's runners do.
  Locks stay where today's code takes them (D4): a lock held across the reads that follow is the lock of the phase that first needs it, and a lock held for one effect alone is taken by that action's runner.
  A verdict function reads the snapshot the flow ended on, and the engine maps it to today's results, errors and log lines.
  Each rule's phase requests, action order, refusals and verdicts are rows of a `checkFlow` table, and each flow shape has one tier1 seam test that asserts the phases and facts read on a real hub.
  The pure functions cards 5, 6 and 10 add, such as the ended-set and Finalize rules and the replay's classification, are rules these flows call; each has its own tier0 rows.
- **Reads that stay readers.**
  `classifyRewrite`, the reflog walk and `reachableAnchor`'s ancestry calls are git answers, not rules: each is the reader of one field of the pull's flow, which takes their results as facts.
  The ended set and its narrowing by this machine's own landing are not readers: they are phases of the flows that read them, the ended-set fields card 5 adds and the Finalize fields card 6 adds, each read only when the rule asks.
  `readEndedSet`, `weftEndedByOrigin`, `Bolt.endedByOrigin` and `withoutFinalizeEntered` keep serving the records push's retry (`pushclassified.go`) and the origin reconcile, the flows of part 2.
  They are written over the same reads and the same core rules the fields use, so the two paths never part.
- **Seams.**
  Card 3 adds every new seam field before a card reads it, so no card refers to a field a later card creates.
  The run-records paths gain the runs root, a run's directory and the self run ID; the status codec gains the unfinished verdict, the Finalize rows and the rewind write, which runs in the adapter (D13).
  Every verb that would use one refuses an unsupplied process before acting, through `fabriccore.RefuseUnsupplied`.
  `Fabric.Pull` refuses a process lacking the run-records paths up front, as `PushPairAnchored` already does, so every later read of a run's directory on the pull and push paths sits behind a refusal; the Finalize check's own refusal covers the status codec, which only a replay of an ended run reads.
- **Every engine branch a core rule feeds keeps a test.**
  A tier1 test is deleted only when a core row holds its rule and no other assertion of it pins an engine read, an error mapping, a mutation entry or an effect.
  Each moved verb keeps one test that asserts its printed mutation entries as a literal list, written against today's code.
- **Change descriptions.**
  Each card's commit lists the tests it deleted with the row that now holds each, and, for each test it kept or moved, the rule that test alone guards, as the parent's added entry asks.
- **Tier0 budget.**
  The new core tests of cards 4 to 11 add about 0.5 seconds to one tier0 run, within the 60 seconds.
