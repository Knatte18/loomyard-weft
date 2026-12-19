```yaml
lens: code-scope
outcome: reported
```

Task: the code-scope lens, which traces each change in the diff to the board entry's goal points.

Per change:
- C1, `internal/dobbyengine/template.yaml:22`: the `orch_wake_batched` default drops `landing` (`"landing,lym-settle"` becomes `"lym-settle"`). This traces to G1, take `landing` out of the shipped default.
- C2, `internal/dobbyengine/template.yaml:8`: the `land_notice` key comment adds "on wakes the orch at once, unless the beam.orch_wake_batched of the task's parent worktree lists landing". This traces to G3, make the key comment say that `land_notice` on means a wake.
- C3, `internal/dobbyengine/template.yaml:22`: the `orch_wake_batched` key comment adds "landing is left out by default, so a task whose beam.land_notice reads on wakes the orch once it lands". This traces to G3, since it is the comment of the key the default lives in. It is also forced by C1.
- C4, `contracts/orchrole/orch-role.md:271-272`: two lines saying the landing notice wakes the orch at once unless its own worktree's `beam.orch_wake_batched` lists `landing`. This traces to G2, make the role text say that `land_notice` on means a wake.
- C5, `docs/overview.md:2623-2624`: the stated default changes from `landing,lym-settle` to `lym-settle`, and a consequence clause is added. C1 forces this: the overview stated the old default and would be stale without it.
- C6, `internal/dobbyengine/autonomyfold.go:156-157`: `haltsChangesLine` stops saying landings are batched and names `lym-settle` as the shipped value. C1 forces this: the notice quoted the old shipped value.
- C7, `internal/dobbyengine/config_test.go:56,78`: the expected `OrchWakeBatched` becomes `"lym-settle"` and the template-defaults row is renamed. C1 forces this: the test pins the resolved template defaults.

Per decision (goal points of the board entry under `## Goal`, `## Scope`; the record has no `Added after Discussion` entries):
- G0, the outcome "A landing of a task with `land_notice` on wakes the orch at once in every hub": built by C1. For the delivery path, `deliversBatched` at `internal/dobbyengine/reportflush.go:54-64` batches only the classes `cfg.OrchWakeBatched` lists, and a key no file sets resolves to the template value.
- G1, take `landing` out of the shipped default: built by C1.
- G2, make the role text say that `land_notice` on means a wake: built by C4.
- G3, make the key comment say that `land_notice` on means a wake: built by C2, with C3 as well.

Findings: none. Every change traces to a goal point or is forced by C1. No goal point lacks a change. No commit in the range carries a `Pattern-Departure:` trailer, and nothing needs one.

Tool calls: none; the inherited context held everything. Throwaway repositories created: none.
