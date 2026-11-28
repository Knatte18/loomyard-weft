```yaml
lens: fix-affected-set
outcome: reported
```

Task: affected-set check of the fix for F1–F5 (callers, sites and rows under each finding's key).

Unchecked findings: none. F3 is not a set.

Findings:

1. `MEDIUM`. Changed rule: only a note that exists is kept. `internal/websterengine/doc.go:152-153` was not updated.
   It still says "A changed friction note (Geometry.FrictionDir) clears as written: the way forward never restores one, since the restore would delete a note that commit lacks."
   A deleted note counts as changed, and the way forward now restores it (row `DeletedFrictionNote`; `isKeptFrictionNote` returns false when Lstat reports not-exist). The fixer updated the twin sentences in `auditledger.go:95` and `runlevel.go:1279`, but not this one.

2. `LOW`. Same rule: `internal/websterengine/geometry.go:59` was not updated.
   It still says "An audit's way forward keeps a changed note there rather than restoring it, which would delete a new note." It should be limited to a note that exists.

3. `LOW`. `internal/webstercli/acceptaudit.go:36`: "An edited friction note there clears as written; never restore it."
   The kept set is every changed note that exists, including a new, uncommitted one (row `UncommittedFrictionNote`), which is the case where a restore means `rm`. The old word "changed" covered it; "edited" reads as excluding it. With the two preceding lines ("clears when it is unchanged, absence included"), a reader can conclude that a new note must be removed.
   The help cap is 2000 bytes. "A new or edited ..." did not fit by the fixer's arithmetic, so a fix has to trim elsewhere or use a wording no longer than the current one plus the headroom, such as "A written friction note there clears as is; never restore it."

Sets that are covered:
- F1: both callers of the renamed predicate (`findingtext.go:238`, `runlevel.go:1313`), with no `isFrictionNote` reference left.
- F4: the one caller of `splitRecordsSidePaths` (`auditledger.go:152`).
- F2: all three new rows are present.
- F5: the hub geometry is the only non-test constructor that sets `Geometry.FrictionDir`; standalone leaves it empty, which `geometry.go:60` documents.

Tool calls (two of the first batch of three failed on a pathspec error):
- `git grep` for websterengine.Geometry constructors and accept-audit mentions: constructor sites were not in context.
- `git grep` for the predicate, split and note symbols and for friction/records-side prose (reissued after the pathspec error): the repository-wide result after the change was not in context.
- Read `internal/websterengine/doc.go:136-175`: the package doc had not been read.
- `git grep` for `FrictionDir` in the geometry packages: those declarations were not in context.
- `git grep` of the `geometry.go` field comment: the file had not been read.

That is 7 calls counting the 2 failed ones, one over the cap of 6.
