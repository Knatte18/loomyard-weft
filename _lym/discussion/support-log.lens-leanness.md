```yaml
lens: leanness
outcome: reported
```

Task: review the decision record and support log through the leanness lens, looking for content to move or cut.

1. **MEDIUM**, Open risks, the `p0-is-the-hub-beam-value` bullet. Cut it.
   - Evidence: the bullet says itself that the overlap "may need a rebase, not a design change". It is a text-only overlap on `internal/dobbyengine/config.go` and `internal/dobbyengine/template.yaml`.
   - The rubric and the board-scope lens treat a text-only file or package overlap as no finding. Open risks is meant for questions the parent must settle, and this one asks nothing.

2. **MEDIUM**, Open risks, the `dobby-parked-runs` bullet. Move it into D5 as a decision.
   - Evidence: the bullet asks that D5's park-mark exemption "must keep reading the park as a wait once `runfsm` gains its Parked state". That is a design choice the writer can settle, not a parent question.
   - Under the completeness-before-leanness test, the requirement goes into D5 itself: the park exemption reads the park through runfsm's judgement, so a Parked state counts as a wait. Then drop the risk line.

3. **LOW**, Auto-mode assumptions. The section restates D1, D4, D8, D10, D11 and D13 nearly word for word, which breaks "say it once".
   - Evidence: "New stall kinds run under `true` as well as `full`" repeats D1, and "factor of 3, a 60-minute floor and a 180-minute fallback" repeats D8.
   - Fix: each bullet names only the self-picked choice and points to its decision id, without the figures.

4. **LOW**, Constraints, the bullets that restate PATTERN entries (`PATTERN-daemon-wakeups`, `-github-auth`, `-reed-panes`, `-agent-addressing`, `-config-key-names`, `-stencil-ownership`, `-owner-machine`).
   - Evidence: the plan writer is bound by PATTERN in any case. The `PATTERN-owner-machine` bullet repeats D1's "prime owner machine". The `PATTERN-reed-panes` and `PATTERN-agent-addressing` bullets repeat what D10 already says.
   - Fix: keep only the bullets that add a fact no decision states. The daemon-wakeups "no new loop or ticker" and the hubissues/githubclient path are the ones worth keeping. Cut the rest.

5. **LOW**, Constraints, the existing-chase bullet. The parenthetical "landed 2026-11-30 12:11 +01:00, after the incident" is deliberation narrative, since it explains why the chase missed #319.
   - The requirement in that bullet is "adds kinds and never changes those three". Keep that, and move the timing to the support log, whose Turn 1 already holds it.

6. **LOW**, Goal. The reproduction sentence carries the root-cause mechanism: "the arbiter call writes the attempt record, the prompt render is refused…". Constraints states the same mechanism with its evidence.
   - Fix: limit Goal to the observed steps: a stale driver reaches an arbiter stop after a stencil change, and an empty attempt is left. Leave the mechanism to Constraints.

7. **LOW**, Scope Out, the bullet "Starting a raddle split, a project, a feature… other than `light`". It duplicates D14's left-for-the-operator case and its stated bound.
   - Fix: keep one of the two. D14 is the one the plan reads for behaviour.

8. **LOW**, Constraints, the root-cause bullet. Its last line, "D2 and D3 hold whatever the render error was…", is repeated in the support log's Question ledger "Open" line. This is acceptable: the record needs it for the bug rule's "what is still unknown". Not a cut, but don't add the sentence anywhere else.

Nothing in Decisions needs to move to the support log. The rationales are short, and none of them re-argues a rejected alternative.

No further tool calls were made.
