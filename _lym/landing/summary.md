# gatecli: summarize long target lists in stderr lines and slot labels

A `gatecli` stderr line that joined every target of a wide scope made an agent read all of them.
Such a line now names a list of up to eight targets whole, and a longer list as a count with a per-directory summary.

## What changes

`renderTargetList` in `internal/gatecli/targetlist.go` renders a target list for a stderr line or slot label.
Its output depends on the list's length:

- Eight targets or fewer are joined whole by the caller's separator, as before.
- A longer list reads as its count and noun, then how many targets lie in each directory one level below the targets' common directory.
  Example: `47 targets (6 under ./cmd, 41 under ./internal)`.
  A target that names the common directory counts under that directory itself.
- When those directories exceed eight, the line reads `47 targets under ./internal`.
- When they exceed eight and the targets share no directory, it reads the count and noun alone.

The renderer now serves every line that joined all targets:

- the narrowed-steps line and the no-package-holds-a-test line in `tierrun.go` and `farmattempt.go`;
- the slot label from `tierSite` in `run.go`, which a waiting run and its holder record carry;
- the edited-test-files line in `cardtiers.go`;
- the budget re-run line and its failure cause in `budget.go`;
- the `//lym:only` refusal and the unmatched-targets note in `only.go`;
- the refusal in `planTierRuns` (`tiers.go`) for targets that no tier's command takes.

`doc.go` states the rule.

## Design decisions

- Only what a line prints, and what a slot label records, shrinks.
  The commands a tier runs still receive every target.
  `budgetRerun` is the one line whose run-log copy keeps the whole package list while stderr prints the summary.
  The holder record carries the slot label's summary, and the budget failure cause carries the summary too.
- The refusal in `planTierRuns` changes wording from "so the targets ./a ./b reach no tier" to "so its targets, ./a ./b, reach no tier", so a summary such as `9 targets` still reads as a phrase.
  `TestPlanTierRuns` carries the new text.
- The limit is one constant, `targetListWholeLimit`, for both the whole-list cutoff and the directory cap in the summary.
- Targets are split on `/`, so the renderer takes `./internal/x`, `./internal/...` and import paths alike.
  `TestRenderTargetList` covers a short list, the limit, a per-directory summary, import paths, too many directories, and targets with no common directory.

## Also in this diff

The `fslink` link-call allowlist and the `lymcwd` working-directory allowlist each gain an entry for `docs/research/platform/account-dir-trials/`.
Those entries do not belong to the target-list change:
they let the `//go:build ignore` trial binaries pass two enforcement scans, as the Landlock trials already do.

## To check by hand

- Run a `gate test` over a scope of more than eight packages and read the stderr lines.
  The unit test covers the renderer, and no test runs a full wide-scope call.
- Confirm the two allowlist entries belong in this change, or move them to their own.

## Merge danger

**Door:** two-way
**Blast radius:** gatecli

Beyond `gatecli`, a reader of a slot's holder record sees the summarized label for a long list.
The two allowlist entries change test files only.
