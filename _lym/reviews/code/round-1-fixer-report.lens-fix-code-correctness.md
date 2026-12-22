```yaml
lens: fix-code-correctness
outcome: reported
```

Task: correctness check of the code changed for F1 and F2.

**LOW**: `internal/loomcli/ruling.go`, the F1 reorder (`if !closed && row.Notify`)
- **Summary:** a `--no-change` ruling can now be recorded on a run whose scope never closed, but the landing text built from it still says the scope closed.
- **Trace:** take a hardener run at `Describe` with `--by parent --call x --no-change`. `scopeClosedAt` answers false, `row.Notify` is false, and the ruling is written. `rulingsSection` then returns "The calls made on the run once its scope closed:" (`ruling.go`, the last line of `rulingsSection`), which is false for this run.
- **Same claim elsewhere:** the `ruling.go` file header, the command's `Short` and the first sentence of its `Long` also say a ruling is recorded once the scope closed.

No other findings:
- **`decisionRuleVerb`:**
  - A non-`Describe` row, or a run with no status file, has `Notify` true and is refused on an open scope as before.
  - `Describe` without the flag refuses before the scope is read.
  - `Describe` with the flag records and posts nothing. A `scopeClosed` error there still refuses, and nothing is written.
- **Tests:** both new rows failed in the gate run made before the code change, so they catch the defect.
- **F2 strings:** the appended clauses add no format verbs, so the `%s` and `%[1]s` arguments are unaffected. The quoted substring in `TestParentReviewAnswerVerb` is still intact, and the `internal/loomcli` run passed after the change.

Tool calls: none.
