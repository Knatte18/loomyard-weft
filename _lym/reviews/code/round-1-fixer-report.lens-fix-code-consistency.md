```yaml
lens: fix-code-consistency
outcome: reported
```

Task: check that the fix change set agrees with its surroundings (lens fix-code-consistency).

Findings whose set I left unchecked: none. F6 (texts about "only ahead"), F5 (row names), F4 (copies of the refusal) and F1 (texts about Land's pull and its waits) were each searched.

1. LOW: `primePollInterval`'s comment in `internal/battenshed/primewaits.go` is now stale.
   It says the interval is "the pause between two reads of the prime's uncommitted paths, or of whether origin holds its tip".
   The F1 fix also uses it in `landProducer.pull` (`internal/battenshed/land.go`) as the pause between two pulls that meet a standing merge.
   The same applies to the `pushWait` comment in `produceroutcomes_test.go`, "the sleeps of a push wait ..., and of a dirty-prime wait", which the new "merge standing ... past the bound" row now uses too.

2. LOW: the F5 fix left the test's name, `TestLandDeps_PullWithAnOwedLandingPush` in `internal/battencli/landpull_integration_test.go`, describing state it no longer sets up.
   The push-ledger setup is gone and the rows were renamed from "Owed..." to "Unpushed...", so no row has an owed landing push.
   No other file refers to the name (the grep for the old row names and for "Land pull" texts found only the definition).

Calls made:
- grep for "only ahead / ahead of origin" across `internal`, `docs`, `contracts`, `pattern`, `plugins`: my context held only the two sites the review named.
- grep for the old row names, the refusal text and `--push-now`: looking for other copies, which my context lacked.
- grep for Land-pull and merge-record texts: looking for siblings of F1.
- grep for remote-refs lock mentions and the `battenshed` package doc: the lock is newly taken by the pull, and my context lacked those texts.
- read the `PATTERN-fabric-core` lock lines, the remote-refs lock section of `PATTERN-gitrepo-client-boundary` and the Land comment in `batten-recipe.yaml`: none were in my context. I found no contradiction with the change.

No throwaway repository was created.
