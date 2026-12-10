```yaml
lens: fix-code-consistency
outcome: reported
```

Task: check the fix set against its siblings, and rerun the searches behind the set-based findings (F1, F4, F5, F7, F9).

Findings whose set I left unchecked: none. I reran the searches for F1, F4, F5, F7 and F9.

**LOW: three docs still give the old cause for F7's warning.**
The fix changed the warning text at three sites (`internal/gatecli/tenting.go:39`, `internal/claudecli/machine.go:332`, `internal/shuttleengine/tenter.go:31`). Each now names the cause from `tenting.Absence()`, which includes "tenter runs on Linux alone". The docs describing that warning still say only "no tenter on PATH":
- `internal/gatecli/doc.go:17` says: "With the switch on and no tenter on PATH, or no such directory, the call prints one warning and runs without tenter."
- `internal/shuttleengine/template.yaml:15` says: "with it on and no tenter on PATH a session starts without tenter and the launch logs a warning".
- `docs/overview.md:1159` says: "with no tenter on PATH or no such directory, the call warns once and runs without tenter".
- `_lym/landing/summary.md` line 30 says: "With the switch on and no `tenter` on PATH, a session or a gate call starts without tenter and warns".

`internal/claudecli/doc.go` was reworded to "no tenter to run". These four siblings were left as they were, so a macOS operator with tenter installed reads a cause the code no longer gives.

Searches that found no gap:
- **F1:** `Argv` has one production caller, `internal/claudecli/machine.go:335`, which now passes `launch.Env`. The `tenting_test.go` call site was updated too.
- **F9:** `gateConfinement` has two callers, `run.go:127` and `redfirst.go:184`, and both pass their verb.
- **F4:** `internal/gaterun/doc.go:46` already carries the caveat. The only other mention of the tag is `child.go:27`, a constant.
- **F5:** no other doc calls `_tenter/grants.yaml` the hub's.

Tool calls:
1. Grepped the `.go`, `.md` and `.yaml` files for the stale wording ("no tenter on PATH", "hub's `_tenter`", "inherited by what it starts"). My context did not hold the sibling docs outside the files the fixer edited.
2. Grepped for `LYM_GATE_CHILD`, tenter argv docs, and the `gateConfinement`, `Argv` and `Absence` callers. This reran the F4, F1, F9 and F7 sets across the whole repository.

I created no throwaway repository.
