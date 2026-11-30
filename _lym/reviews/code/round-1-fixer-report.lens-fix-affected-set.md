```yaml
lens: fix-affected-set
outcome: reported
```

Task: fix-affected-set check of the burler fix change set.

Findings left unchecked: none. F10 and F11 are the parent's decision findings, so they were not in scope. F1, F2, F3, F6, F12, F13 and F14 were checked as sets. F4, F5, F7, F8 and F9 were checked from context.

1. `LOW`, `internal/dobbyengine/template.yaml:2`, a sibling of F1.
   - The `hub_max_runs` comment still says "set it at the prime or the hub, never in a beam".
   - Since F1 made it a machine key, the machine override (`--layer machine`) is a third valid place, which the comment omits. The local layer, the prime's included, now refuses the key.
   - The updated `ConfigSpec` doc and `_lym/landing/summary.md` both say "machine override", but this operator-facing comment does not.

2. `LOW`, `internal/battencli/cli.go:59`, F12 against F7.
   - The package doc now says the header carries "its `beam.max_runs` and `beam.hub_max_runs`" unconditionally.
   - After F7 the view omits the hub cap when the hub read fails. The `View` doc says "when read", and `overviewdobby.go:32` says "when the view carries it".

No other set members are missing:
- No "within one start" wording remains in `internal`, `docs` or the change description.
- No test or caller sets `hub_max_runs` in a local layer.
- All four F6 rows exist.

Tool calls (4 of 6):
- grep for "all keys open" and local-layer `hub_max_runs` statements: the context held no repo-wide search for them.
- grep for the old overshoot-bound wording: needed to confirm no copy was left outside the edited files.
- grep for `beam.max_runs` / "max runs" sites without the hub cap: the context had no full list for F12 and F14.
- grep for beam local-layer writers and `LocalDenied` consumers: the context held no list of tests writing the beam local layer.
