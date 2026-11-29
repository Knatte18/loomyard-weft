```yaml
lens: fix-proposal
outcome: reported
```

Task: fix-proposal lens, challenging each reviewer proposal the fixer carried out.

**1. MEDIUM: F1, `refsOverlap` case 3** (`internal/batcher/dag.go`; edge list in `batcher/doc.go`; the new `new.go#Foo` row in `dag_test.go`)
- The third case, "one names the file the other's member lies in", never fires for a member glyph as quarry spells it.
- Quarry's `docs/glyph.md` §2 says a Go unit is the package directory (`internal/logger#dualHandler.stderr`), and a C# unit is the namespace.
- `RefFile` returns false for both, since `internal/a` has no file extension and a C# unit is not a path.
- So `Create internal/a/new.go#` followed by `Edit internal/a#Foo` (or `plan:internal/a#Foo`) still makes no edge. If the creating card does not fit, the dependant can still move ahead of it, which is F1's first case.
- The new test passes only because it uses `internal/a/new.go#Foo`. `Parse` accepts that string, but it is not the Go member spelling.
- A sound edge would have to be conservative: a file ref against a member whose package directory is the file's directory, as `RefCovers` treats a file cover. Otherwise the docs should stop claiming this case.

**2. MEDIUM: F2, the kept begun batch** (`PendingPartitionKeepingBegun` and `beginBatch`)
- The begun batch now runs first even when a plan edit has made one of its cards depend on an unbuilt card outside it.
- Concrete case:
  - A non-adjacent batch {1,3} stops, with card 2 left out (over budget).
  - Plan review edits card 3's `Uses` to name card 2's target, or adds a Delete group to card 3.
  - The card set is unchanged, so `reenter` passes.
  - {1,3} then runs before card 2, although card 3 now depends on card 2.
- The old code refused whenever the regrouped first batch differed. The new code runs it silently.
- This contradicts "no card ever runs in an earlier batch than a card it depends on" (`summary.md`, the `Batcher` contract and `batcher/doc.go`).
- The reviewer's proposal checks only that the recorded ids still exist. A dependency check of the kept cards against the lower-numbered remaining cards is what is missing.

**3. LOW: F9, the new `ParseReport` doc** (`internal/runplan/report.go`)
- The doc says "the list is only advice, so it never fails a report", but the code does not hold that.
- `dec.KnownFields(true)` and the typed decode still fail the whole report on a misspelled key in a reads entry (`line:`, `hold:`) or on a plain-string entry (`- internal/a/a.go`).
- Either narrow the sentence to a missing `path` or `holds`, or decode reads leniently.

I found no concrete breakage in the proposals for F3, F5–F8 or F10–F16.

Tool calls:
1. Read `internal/gatecli/cardverify.go`, grepped Webster's stencil and the `card-verify` references, and grepped quarry's `glyph.md`: my context lacked how the verb behaves and which strands may run it.
2. Read `glyph.md` lines 25–75 in the quarry module: my context lacked how a Go or C# member's unit is spelled.
