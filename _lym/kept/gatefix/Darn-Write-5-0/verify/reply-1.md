## Fixed (commit 4be9aee20)

`TestCLIForm_EveryCommand`, in `internal/rewritecli/cli.go`:

- `lym rewrite divide` and `lym rewrite check` now carry the role audience.
- `divide`'s `Use` is now `divide <round>`; its help text already lists the rounds.

`lym gate test ./cmd/lym` passes (tier0).

## Left: not in the report, and not caused by the fix

The next run of this gate will probably fail on the first item.

- `internal/rewritecli` `TestRewriteFilesDividesAndChecks` (tier1) failed in both runs after the edit, with
  `no fresh subagent of a session in ... has a prompt that opens with "Rewrite block short-001."`.
  It passed in the gate run before the edit (`.lym/verify/verify-1.log`).
  The edit changes only annotations and the `Use` string.
- Likely cause, from reading the code and not confirmed:
  `findWorker` in `internal/rewriteengine/check.go` skips a session whose file time is before `plan.Created`.
  `plan.Created` comes from `time.Now()`, and a file time can lag it by a few milliseconds,
  so a transcript written right after `divide` can be skipped.
- Budget findings in the same gate run: `internal/rewritecli` declares 1 test and `internal/rewriteengine` 2,
  past 0 at the merge base.
  I raised no baseline.
