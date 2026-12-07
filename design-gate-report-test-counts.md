# Keep per-call test counts in lym gate report

`gate-report-test-counts` · Note · enhancement, gate

## What was seen (2026-12-07)

After pyt's farm trial landed, the pass and fail counts of its pytest calls could not be read back: `lym gate report` gives runs and times per call, and the traces holding the counts lived in the task worktree, which teardown removed.

## Idea

Record each gate call's test counts where `lym gate report` reads them, so a landed run's counts survive its worktree.