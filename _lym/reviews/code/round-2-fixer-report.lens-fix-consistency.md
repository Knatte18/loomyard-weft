```yaml
lens: fix-consistency
outcome: reported
```

Task: fix-consistency check of commit `731bbdd21` (F1) and the `_lym/landing/summary.md` edit.

**Findings**

- **LOW.** Changed behaviour: `Parks.Of` now refuses the release of a front task under a parked project. The comment on `fixFilingError`, which this reaches, was left stale.
  - `internal/adoptcli/fixloop.go:353` says "The hold stands meanwhile, and its try count is unchanged."
  - A refused release happens after `between` has run. `File` calls `deps.FixHold(slug, tries+1)` (`fixloop.go:291`) before `deps.Release`, and `failedEnd`'s doc (`fixloop.go:218`) says the hold "is written with the try count plus one between the entry's creation and its release".
  - So under a parked project the filing fails at the release with the try count already raised. Each re-run of the failing check removes the draft fix task (case 4), files another and spends another try, until `beam.adopt_fix_tries` runs out.
  - The comment was already wrong for any release error. This change makes that path reachable deterministically.

Nothing else in my lens disagrees with the change. The search of `internal`, `contracts`, `plugins`, `docs/overview.md` and `manifests` shows no remaining wording of the front-task exemption. The `boardengine` `# Park` section, the `dobbyengine` start rule, the test doc comments and rows, and the summary agree with the code. The front-task statements in `dobbyengine/doc.go`, `fronttask/doc.go`, `docs/overview.md` and the board `SKILL.md` do not claim the exemption.

Throwaway repositories created: none.

Tool calls:
1. `git grep` for front-task and fix-task wording in docs, contracts and plugins, to find twins; my context held only a `park`-filtered search.
2. `git grep` for try-count claims in `adoptcli`, plus a repo-wide exemption search whose pathspec failed; my context held only part of `fixloop.go`.
3. `git grep` for remaining park wording, a read of `dobbyengine/doc.go:135-196` and a park search of `docs/overview.md`; my context held none of these spans.
