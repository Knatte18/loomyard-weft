```yaml
lens: code-affected-set
outcome: reported
```

Task: the code-affected-set lens. For each change, I traced what it forces outside the changed lines.

**Per change, the set found:**
- **`gitrepo.LogQuery.MessageFilter` and `logEntry`:** the only caller that sets it is `lastTransitionCommit` (`handover.go:473`). Every other `Log` caller leaves it nil, so their walks are unchanged. Its doc comment is on the field (`historyreads.go:134-136`). Its test is the `TestReportReads` Log table rows. No PATTERN entry or doc names `LogQuery`. Covered.
- **`lastTransitionCommit` now stops early:** it is reached through `lastTransitionCodeTip` from `handover.go:182`, `handover.go:233` and `pushclassified.go:466`, and directly from `readCodeTipFromHistory` (`originreads.go:181`). All of them consume only the newest match, so none is left wrong. The summary's claim that the change also serves the hand-over and push-classification readers holds. Covered.
- **`OriginCodeTip` keeps a reading per key:**
  - The callers are `battencli/codetipsettle.go:48`, which settles and then pushes or gives up, and `pairteardown/runread.go:163`.
  - `pattern/PATTERN-run-fsm.md:74-78` still describes `OriginCodeTip` correctly and names `TestOriginCodeTip`, which still holds.
  - The package doc `doc.go:155-158` was updated.
  - The exported `OriginCodeTip` doc comment (`originreads.go:92-97`) was not updated: it says nothing about the kept reading. That is covered only in part (finding 1).
- **`fabricengine.HeadContains` keeps an answer per worktree:**
  - The callers are `battencli/codetipsettle.go:61`, `pairteardown/runread.go:165`, and `StencilSource`'s `Build` (`warpforward.go:158`).
  - `StencilSource`'s doc still holds: Build asks at most once per Source, and a pass with no drifted stencils runs no git.
  - The `HeadContains` doc comment was updated. Covered.
- **`gitkit.RemoveLooseObject`:** it is new, test-support only, and lives in the test-support package the `PATTERN-test-only-code` entry in `PATTERN.md` permits. Covered.
- **Process-wide mutable caches against the repository's rules:**
  - `pattern/PATTERN-test-speed.md:231` says a test that touches process-global state skips `t.Parallel`. The new tests do touch the caches. Each fixture's temp paths give them distinct keys, so they don't interfere, and I raised nothing.
  - `pattern/PATTERN-gitrepo-client-boundary.md:31` warns about a cached go-git handle reading a stale pack index. The diff caches answers, not handles, so that rule is not hit.
  - No entry forbids a package-level cache, and no declared PATTERN changes are rendered for this round.
- **Commit messages:**
  - The `Root-Cause:` trailer on 4d5419da names the defect the diff removes: history recomputed on every call while the refs had not moved.
  - Neither commit carries a `Pattern-Departure:` or `Loosened-Check:` trailer, and none is needed: the changed `Log` table only gains rows.
  - Commit 5aaba9a only touches comments.
  - Covered.
- **Stencils:** the diff changes none, so stencil wording does not apply.

**Findings:**

1. LOW, consistency, `internal/fabricengine/originreads.go:92-97`. The exported `OriginCodeTip` doc comment does not say that it keeps its newest reading per slug for the process and gives it again while the records tip and origin's code tip stay put. A caller judging whether the function fits a destructive decision has to find that out from the package doc (`doc.go:155`) or the unexported `readCodeTipAt` (`originreads.go:143-146`). `HeadContains`, by contrast, states its kept answer in its own doc comment (`warpforward.go:73-74`). Evidence: `originreads.go:92-97` and `warpforward.go:71-74`.

Tool calls:
1. A grep for the callers of `lastTransitionCommit`/`lastTransitionCodeTip`, and for markdown and package docs that name the changed symbols: the manifest held their definitions but not every caller or doc reference.
2. A grep of `pattern/PATTERN-run-fsm.md` and the rule docs for code-tip and cache rules, plus a read of `doc.go:140-160`: the manifest had not read those pattern files or the context around the new paragraph in `doc.go`.
