```yaml
lens: fix-affected-set
outcome: reported
```

Task: fix-affected-set check of the fix's change set.

Findings left unchecked: none of the set-premised ones (F5, F6, F7, F8). F1–F4 and F9 name single sites, so I ran no search for them.

1. **LOW**: `_lym/landing/summary.md`, `## Design decisions` (F5). The text still says "The cost is about two seconds of wall time per budget re-run". Since F5, only a re-run whose first run was local pays two reads. A farm re-run pays none, and a farm re-run that falls back to this machine pays one.

2. **LOW**: `internal/gatecli/doc.go:589` and `pattern/PATTERN-test-speed.md:299` (F5). Both say a re-run on this machine is unconfirmed when other work kept it busy "just before or after it". For a local re-run after a farm first run, `budget.go` no longer reads the load before it, so load seen only before it does not count. F5 updated the `budget.go` docs and the summary's mechanism paragraph but not these two.

3. **LOW**: `docs/overview.md:1224` (F7). It says "a hub's `build` step runs once per call inside the slots of the first tier that sets `shared_build`" with no mention of the crash rerun, the same omission F7 fixed in `docs/dotnet-hub.md`. `internal/gateslot/template.yaml:17` and `:56` also say "once per call on this machine" without it. `internal/gatecli/doc.go` and `pattern/PATTERN-gate-slot.md:28` already state the rerun.

F6 and F8: no further members found.

Throwaway repositories created: none.

Tool calls:
- grep for "build … once" statements: my context lacked the other docs that describe how often the build runs (F7).
- grep for rerun and runner-crash wording: my context lacked the other record and rerun docs (F6).
- grep for `TierExitCode` and "before or after", plus the `PATTERN-test-speed.md` lines: my context lacked the callers and that pattern entry's text (F8, F5).
