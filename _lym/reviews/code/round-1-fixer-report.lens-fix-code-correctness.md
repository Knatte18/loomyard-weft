```yaml
lens: fix-code-correctness
outcome: reported
```

Task: correctness check of the fixer's change set (lens fix-code-correctness).

- **LOW** — `internal/beamcli/dobbydeps.go` (`tickBoard`, `TickStarts: settings.forget`) and `internal/dobbyengine/loop.go` (`tick` calling `d.deps.TickStarts()`): no test pins that the cached board reading is dropped at each tick.
  - Delete either the call in `tick` or the `TickStarts` wiring and `tickBoard` keeps its first reading for the dobby's whole life. `LandNotice` and `RunWatch.Level` would then never see a board change to `run_settings` or project links.
  - The existing seam test (`dobbydeps_integration_test.go`, around lines 992–1011) changes only the worktree's `beam.yaml`, which is read live, so it would still pass. The fixer added no test for this invalidation and red-checked none.
  - The code as written is correct: `landNotices` and `runWatch` are reached only from `tick`, after `TickStarts`.

No other correctness findings. I traced these:

- the adopt resolve and takeover order for added and already-local pairs;
- the account-row drop before `top.Add`;
- the beam-head versus entry-head way forward;
- the Account column;
- the unread `Account` on a chain that does not build;
- the new tests against their breaks.

Outside this lens, one note: `runAutonomyStamps` (`autonomy.level` in `Runs`, `RunsOf` and the severe step) still reads the board once per run through `hubgeom.AutonomyWithRefusal`.

Tool calls:
- One grep for the callers of `landNotices`, `runWatch`, `tick` and the two seams, and for test pins of the changed table header, message and `shuttleengine.Worktree` literals. My context did not show all callers or the tests in other packages.
