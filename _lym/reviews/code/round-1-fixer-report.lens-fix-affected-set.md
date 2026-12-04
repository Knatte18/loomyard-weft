```yaml
lens: fix-affected-set
outcome: reported
```

Task: fix-affected-set lens, rerunning the searches behind the fixed set findings (F2, F3, F5) to find members the fix missed.

**Unchecked findings:** none of the fixer's set findings. F6 and F7 are single sites, and F1 and F4 are `decision` class, so the fixer does not own them.

**Findings:**

1. **LOW**, `internal/gatecli/farmdoc.go:115-116` (F5's set): the package doc still says upkeep checks "run here only while no farm is up", the overstatement F5 had the fixer remove from `docs/gate-farm.md`.
   - Evidence: the text reads "so the upkeep checks leave this machine to the hub's working runs and run here only while no farm is up."
   - The corrected `docs/gate-farm.md` now says they also run on the hub's machine "when the call's own `--host` names it, or when a bar or a failed farm attempt keeps a tier run there", so the two disagree.
2. **LOW**, `_lym/landing/summary.md` (F5's set, in a file the fix edited for F6 and F7): the change description still states the old overstatement and drops the `--host` qualifier.
   - Line 5 reads "on the hub's machine only while no farm is up".
   - Line 20 reads "On an upkeep call the pass stands on the farm", but an upkeep call with `--host farm` still reruns such a pass locally, because `toolSkipsStand` is `upkeepOnFarm(request)`.
   - Line 17 reads "an upkeep call prints why a barred tier run stays on this machine", which holds only with no `--host` or with `--host farm`.

**F2:** the search found no other statement that only `--host` overrides `farm: false` or `beam.gate_host`. The `--host` flag help (`internal/gatecli/cli.go:153`) and the `GateHostKey` doc make no such claim.

**F3:** the search found no other agent-facing upkeep step that needs the skip-line rule. The only board-tidy upkeep fragment is the one edited.

Outside the fix's text: the bar message at `internal/gatecli/farmroute.go:160` also names the `"upkeep"` gate key as an override without saying "with no `--host`".

No throwaway repositories created.

**Tool calls (3):**
- `git grep` for placement-override statements: my context held only the sites the fixer had read, not a repo-wide search after the change.
- `git grep` for upkeep and missing-program-skip statements: same reason, for the F3 and F5 sets.
- `git grep` for the `--host` flag help, the `GateHostKey` doc and `--host` mentions in the gate docs: my context did not show the flag registration or `internal/beamsetting`.
