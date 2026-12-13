```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the reviewer's proposals the fixer carried out (F3 and F8 text).

**MEDIUM**: "A surviving commit's time is then that of its folded group's commit." This is in `docs/overview.md` (both places), `internal/reportengine/doc.go` `# Raddle`, `ComputeRaddle`'s doc comment, and the `raddle` help in `internal/reportcli/raddle.go`, where it is worded as part of one sentence.
It is false for stores folded into the baseline, which is the case with the largest effect.
The baseline is the root commit, and `listStoredSketches` skips it (`len(commit.Parents) == 0` then `continue`, `raddle.go:158`).
A store whose adding commit was folded into the baseline therefore gets no filing time at all (zero), not the baseline commit's time.
It then counts every part-slug tag before the next store's filing, as `ComputeRaddle`'s own comment says of a root-commit store.
That includes runs made before the store was filed, and runs of an earlier same-slug store that the fold removed.
The text should say that a store folded into the baseline has no filing time and counts earlier runs, and that any other surviving store takes its group commit's time.

**LOW**: "It misses a store added and removed within one folded group, or removed before the baseline." Same places.
The list leaves out a store added in an earlier group, then removed and re-filed under the same slug within one later day group.
The group commit then only modifies `store.json`, so the walk sees no deletion (`kept` is true at `raddle.go:166-174`) and the old store is not read.
`rewritten` is true, so the walk goes on to the old store's adding commit and gives that time to the new store (`raddle.go:175-181`).
The new store then also counts the old store's runs.
This needs a prune and a re-file of one slug on the same UTC day.
"A store removed within a folded group, whether or not its slug is filed again there" would cover it.

F8: no findings. A folded commit takes a new squash message, so the folded tip has no twin, and `boltrealign.go` keeps the ordinary replay for a head past it, as the added sentence says.

Tool calls: none.
