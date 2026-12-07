```yaml
lens: fix-affected-set
outcome: reported
```

Task: check that the fix covers every member of each finding's set (fix-affected-set).

Unchecked findings: F5, F6 and F9. Their premises are not sets of sites, and F6 is decision-class.

1. **LOW** — the F7 fix (`docs/overview.md`, `docs/dotnet-hub.md`): `pattern/PATTERN-gate-slot.md:25` still states the old rule with no crash rerun.
   Evidence: "The hub's shared build step runs once per `lym gate test` call, inside the slots of the first tier that opts into it."
   The branch diff touches nothing under `pattern/`.

2. **LOW** — the same F7 set: `internal/gateslot/template.yaml` still describes `shared_build` and `gate.build` without the rerun. This is the text a hub owner reads in their `gate.yaml`.
   Evidence: line 17, "runs the hub's gate.build step first, once per call on this machine", and line 56, "The build a gate.tiers.&lt;tier&gt; entry with shared_build runs once per call on this machine".
   The shorter Go docs `internal/gateslot/config.go:163` ("a gate call runs once for every tier") and `internal/gateslot/tiers.go:59` ("runs once for all") say the same.

The sets for F1 (build summary line printers), F2 (how the build's exit is read), F3 (refused-rerun return), F4 ("not rerun" statements) and F8 (`RunRecord.Rerun` doc) turned up no other missed member.

Tool calls:
- grep for "once per call", "builds once" and "not rerun" across the repo: my context only held hits from `doc.go`, `overview.md` and `dotnet-hub.md`.
- grep for `Rerun`, `buildDone` and `BuildSummaryLine` consumers: my context lacked the sites outside the files read.
- read `pattern/PATTERN-gate-slot.md` around line 25, `run.go` around its `record.Rerun` use and the branch diffstat: none of these were in context.

I created no throwaway repositories.
