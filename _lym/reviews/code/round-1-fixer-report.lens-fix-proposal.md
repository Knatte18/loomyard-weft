```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the F1 and F2 proposals that the fixer carried out as proposed. Two findings, both LOW.

**1. LOW: `docs/overview.md`, the F1 sentence "It then checks every item again, and it exits non-zero while an item of that check is missing, below its floor or refused".**
The proposed wording ties the exit code to the check after an install, so it says nothing true about a run with no install.
- Without a terminal, after a "no", or with nothing to install, no second check happens.
- The verb still exits non-zero there, because `runSetup` tests `result.Complete()` on every path (`internal/machinecli/setup.go`).
- The replaced sentence ("exits non-zero while an item is missing, below its floor or refused") covered those runs.

A fix is to say "exits non-zero while an item of its last check is missing, …".

**2. LOW: `internal/machinecli/setup.go`, `output.ErrFields(out, …, fields)` on every `Setup` error.**
A refusal made before any install now carries `"setup":{"items":null}`, which is not the "empty setup object" the review called acceptable.
- Take `lym machine setup --language zig` at a terminal.
- `Summary` renders the fields of a failed envelope too (`internal/output/summary.go:74-79`).
- The `setup` map has one key, so `isEmpty` is false and `field` writes `setup:`. Its only child, the null `items`, is skipped.
- The operator gets `failed: …` followed by a bare `setup:` line with nothing under it.

A fix is to use `ErrFields` only when `result.Installed` is true and keep `output.Err` for the refusals.

Outside this lens, not a finding against the fix: the summary cuts each `install_problems` line at its first line break (`summary.go:179`). A multi-line `detail` therefore hides `docs` and `item`, which are later keys.

Tool calls:
- `grep` for "readable summary" and `ls internal/clihelp`: my context did not show where the summary renderer lives.
- Read `internal/output/summary.go`: my context did not show how it renders the fields of a failed envelope.

I created no throwaway repositories.
