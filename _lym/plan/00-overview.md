---
format: 5
approved: false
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
6 — replay-classification — move the replay's classification into the core and its board and heddle tests to their modules
7 — pull-verdicts — move the pull's weft and warp decisions into core judges
8 — bolt-and-hub-pull-verdicts — move the Bolt pull's and hub pull's decisions into core judges
9 — fast-forward-and-parent-tips — run the fast-forward as a core flow and judge the parent relation in the core
10 — head-answer-rule — move HeadContains' kept-answer rule into the core
11 — reconcile-verdicts — move the reconcile sweep's verdicts into the core

## Shared Decisions

- **Two shapes of core rule.**
  A verb with a short, ordered list of effects runs as a core flow through `runRule`, with phase requests, an action list and a verdict: the code-tip settle (card 4) and the fast-forward (card 9).
  A verb whose today's code interleaves a read with a decision at every step, the pull's two arms, the Bolt pull, the replays, the hub pull and the reconcile sweep, asks a core judge after each read, the shape `fabriccore`'s merge checks already take for a check over several git answers.
  That keeps D2's promise that no verb starts more git processes than its current reads, and D4's guards and locks where they are.
  Each judge's every answer is a tier0 row.
- **Reads that stay in the engine.**
  `classifyRewrite`, the reflog walk and `reachableAnchor`'s ancestry calls are git answers, not rules, and stay in `internal/fabricengine`; the pull's judge takes their results as facts.
- **Seams.**
  Card 3 adds every new seam field before a card reads it, so no card refers to a field a later card creates.
  The run-records paths gain the runs root, a run's directory and the self run ID; the status codec gains the unfinished verdict, the Finalize rows and the rewind write, which runs in the adapter (D13).
  Every verb that would use one refuses an unsupplied process before acting, through `fabriccore.RefuseUnsupplied`.
  `Fabric.Pull` refuses a process lacking the run-records paths up front, as `PushPairAnchored` already does, so every later read of a run's directory on the pull and push paths sits behind a refusal; the Finalize check's own refusal covers the status codec, which only a replay of an ended run reads.
- **Every engine branch a core judge feeds keeps a test.**
  A tier1 test is deleted only when a core row holds its rule and no other assertion of it pins an engine read, an error mapping, a mutation entry or an effect.
  Each moved verb keeps one test that asserts its printed mutation entries as a literal list, written against today's code.
- **Change descriptions.**
  Each card's commit lists the tests it deleted with the row that now holds each, and, for each test it kept or moved, the rule that test alone guards, as the parent's added entry asks.
- **Tier0 budget.**
  The new core tests of cards 4 to 11 add about 0.4 seconds to one tier0 run, within the 60 seconds.
