# Wake the orch at once on a landing notice by default

A task whose `beam.land_notice` reads on owes its parent orch a line once it lands.
The shipped `beam.orch_wake_batched` default, `landing,lym-settle`, put that line in the dobby's batched `[dobby report]`,
so an orch waiting on a landing to lift its holds heard of it up to `beam.report_batch_min` later.
The default is now `lym-settle`: the landing notice wakes the orch at once in every hub that does not list `landing` itself.

- `internal/dobbyengine/template.yaml`: the `orch_wake_batched` default drops `landing`.
  Its comment and the `land_notice` comment say that on means a wake,
  unless the task's parent worktree lists `landing` in `beam.orch_wake_batched`.
- `contracts/orchrole/orch-role.md` and `docs/overview.md` say the same.
- `internal/dobbyengine/autonomyfold.go`: the notice a hub at halts gets on the move to two autonomy levels names the new default,
  so it no longer tells such a hub that its landings are batched.
- `internal/dobbyengine/config_test.go`: the resolved template defaults expect `lym-settle`.

## Design decisions

- `landing` stays a batchable class.
  A worktree that wants its landings in the batched report lists it in its own `beam.orch_wake_batched`;
  the role text and key comments name that exception.
- No reinterpretation ships with the default change.
  A hub that never set the key gets the new default, which is the intent;
  a hub that set the key keeps its own value.

## Merge danger

**Door:** two-way
**Blast radius:** dobby
