```yaml
lens: fix-consistency
outcome: reported
```

Lens: fix-consistency. I checked whether the round-2 changes to `decision-record.md` and `support-log.md` agree with the text around them.

**[LOW] D6 now changes Go and .NET, but Scope doesn't say so**
- **Changed text:** the new D6 paragraph, "For every language, an attempt whose worktree toolchain is none of those falls back to this machine before it sends the run…", and its new tier0 acceptance row, "a worktree toolchain that is neither the listener's provisioned one nor one the farm holds keeps the run on this machine, naming both versions."
- **Problem:** D6 now changes how Go and .NET farm attempts are placed, and it adds fields to the farm listener's state record (the toolchains it provisions and those the farm's hello reports holding). Scope's "In" list still bounds the farm work to "The `python` farm language: its toolchain (D6) and its dependencies (D7)". A reader of Scope would not expect a placement change for every language.
- **Evidence:** the Scope "In" bullets in `_lym/discussion/decision-record.md`. No existing test pins the old path, where the farm refused and the run went back to this machine. `internal/gatecli/farmrun_integration_linux_test.go` contains "farm holds no" only in a helper's comment (`awaitIdleFarm`). So D1's row "the existing go and dotnet gatecli tests pass unchanged" still agrees with the change.

Everything else I checked still agrees:
- **D4's dropped `--continue-on-collection-errors`:** no later text still relies on it. The D4 bound on a `conftest.py` that "ends at exit 4 with no XML" matches the narrowed failure bullet. The support-log's Round 1 F2 line is history.
- **D3's farm JUnit carrier:** the local `--junit-xml=<file>` form at the front of `{args}` and the farm's `"$LYM_JUNIT_FILE"` form are both stated. They agree with D2's "one run of the tier's command" and with the new `farmBar` rule for several invocations.
- **D3 acceptance row:** it names the results-chunk frames and the bar for several invocations, which matches D3.
- **D4 acceptance row:** "counts red at exit 4" matches the rewritten Constraints and D4.
- **`--relocatable`:** D5 and D7 both carry it, and the farm acceptance row's "the `.venv` runs from another directory" agrees. D8's `gate.build` bullet points at D5 rather than repeating the flag.
- **Anchor `.venv` requirement:** D6 points to D8 for it, and D8's farm bullet carries it.
- **Open risks:** it now hands the CPython relocation fact to the parent. The support-log ledger's new "Open for the parent" line says the same. The farm acceptance row makes no claim that conflicts.

Extra tool calls:
1. `grep -rln` for the farm refusal strings in the gatecli and farmserve tests. My context had no test file, and I needed to know whether a test pins the Go and .NET refusal-then-rerun path that the every-language rule replaces.
2. `grep -n -B3 -A3` on `farmrun_integration_linux_test.go`, to see whether the match was an assertion or a comment.

I created no throwaway repository.
