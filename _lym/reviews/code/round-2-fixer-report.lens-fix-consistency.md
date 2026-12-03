```yaml
lens: fix-consistency
outcome: reported
```

Task: fix-consistency check of this round's change set (F1 lock around reset, F2 measurement text, F3 own-branch test and wording).

**1. LOW** — `internal/fabriccore/teardownjob.go:55` (twin of the reworded F3 docs)
The comment still reads "A removal of a pair standing on a branch made for another slug sets it to the job of the slug's own branches."
The fix replaced this wording in `removal.go`, `remove.go`, `verbresults.go`, `fabric.go`, `fabriccli/doc.go` and `docs/overview.md`, because `knut/<slug>` now takes the own-branch path although it names the same slug. This sentence now states a narrower condition than the code holds.

**2. LOW** — `internal/fabriclayout/origintypes.go:354` (same twin)
"It is set only when the removed pair stood on a branch made for another slug and that tip differs from WeftTip."
The "only when" is now false for a checked-out colleague branch ending in `/<slug>`.

**3. LOW** — `_lym/landing/summary.md`, "One repository handle per run listing": "Neither table therefore measures the change"
The zero-git-process observation and the dobby-live explanation come from the six new `strace` calls. The earlier CPU table's calls ran at another time, possibly with another installed build, and nothing the fixer read records whether the dobby was live or whether those calls read a run. The sentence states it for both tables as fact. It should be marked as inferred from the same command on the same hub.

No other disagreement found. The `parent.go` seam doc, the `runpusher/doc.go` paragraph and the summary's F1 text agree with `resetUnderParentLock`. `PATTERN-landing` and `docs/overview.md` hold no description of the pusher's reset that the lock change contradicts.

Tool calls:
1. `git grep` for "another slug" and "parent lock" wording and the pattern files: my context held only the files the fixer opened, not other sites of the wording.
2. Read `pattern/PATTERN-landing.md` and grepped for reset descriptions and "another's" wording: neither the pattern text nor those sites were in context.

No throwaway repositories created.
