# The status line records a run's row name as its kind

A session's status line passes `--kind` to `claude statusline`, and the account ledger and its forecast group usage by that kind.
The flag help, `StatusLineCall.Kind`, the ledger entry and `docs/reference/claude-accounts.md` all describe the kind as a run's row name, such as `Darn-Write`.
The code recorded the strand's role segment instead, such as `darn` or `<prefix>-<seat>`, because `shuttleengine.Spec` carried no row name.
Every darn row therefore recorded `darn`, and the forecast's groups were coarser than the docs say.

## What changes

- `shuttleengine.Spec` gains `RowName`: the recipe row whose producer, perch or fixer the run is, empty for a run no row spawns.
- The claude engine's `sessionKind` takes the row name first, then the role (`orch` for an orch), then the agents.yaml role, then `session`.
  A table test in `claudeengine/statusline_test.go` pins that order.
- `seatengine.Table` gains `RowName` and copies it into every seat's spec.
- The row name is filled where a run spawns a session:
  - the multi-LLM producer names its table for its row, which covers every seat-table row (the darn writer, discussion, plan, parts, raddle, describe, ahead check and drift);
  - the landing fixer, fix review and ahead-align sessions name their table for the row they serve;
  - burler's review and fix halves take the row through `RunOpts.RowName`, which the shed producers set;
  - the bouncer's seed, judge and verify sessions take the row from `BouncerConfig.Name`;
  - the tackler takes the row the driver was on when it stopped;
  - the gate fixer takes the row through `gatefixer.Spec.RowName`;
  - webster's Master and weaver's batch attempts and verify fixers take the row through their `RunDeps.RowName`, which the shed adapters set.
- Webster records the row in its state as `masterRow` at each Master spawn.
  `recover-batch`, `fix-plan` and `fix-verify` run as separate processes, so they read the row from there.

## Design decisions

- Sessions no row spawns keep recording their role: the operator's session, `shuttle open` sessions, the gate's card fixer for a detached run, and a standalone webster or burler run.
- The arbiter keeps recording its role; this change leaves its spawn site as it was.
- The tackler and the bouncer's sessions record the row they serve, so their usage groups with that row's.

## Merge danger

**Door:** two-way
**Blast radius:** accounts
