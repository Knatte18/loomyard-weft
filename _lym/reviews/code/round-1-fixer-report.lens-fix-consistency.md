```yaml
lens: fix-consistency
outcome: reported
```

Task: check the change set for sibling text and twins the fixes left stale.

**Finding 1 — LOW — `docs/overview.md:1163`**
- The line still says "a run gets each on PATH and the dependencies the worktree's lock files name in it". It sits in the `gate.farm.toolchains` paragraph.
- F8 and F10 changed the twin sentences in `internal/gateslot/template.yaml:87` and `docs/gate-farm.md:215`. They now say a python entry sends its CPython alone, with no wheels. F9 edited this same overview paragraph, at lines 1157 and 1158, but left line 1163 as it was.
- A reader of `docs/overview.md` still gets the claim F10 corrected, for a python entry in `gate.farm.toolchains`.
- Evidence: grep for "lock files name" returns exactly `docs/overview.md:1163` and the already-fixed template line. The overview's Python-farm sentences below it (lines 1164–1166) describe a Python hub's own farm, not an extra language.

**Finding 2 — LOW — `docs/gate-farm.md:221`, `:223`, `:231`**
- These lines keep the leaf key names `farm: false` and `results: junit`.
- The same short form, in `docs/python-hub.md`'s prose, was F2's defect. The review located F2 in `docs/python-hub.md` only and said `docs/gate-farm.md` "already uses the same short form".
- The fix therefore left the identical defect in the file this change also edits. It is outside the review's stated location, so I'm reporting it, not asserting it is required.
- Evidence: the grep above lists the three lines with the short keys.

**No finding on the rest.**
- The three listed "go or dotnet" / "Go or .NET" phrasings are gone: grep finds no remaining match in `docs`, `internal` or `pattern`.
- The F15 message is consistent between `internal/gatecli/farm.go:282` and the new assertion in `farm_test.go:387`.
- The F6 and F7 doc comments match their code.

**Throwaway repositories created:** none.

**Calls made:**
1. One `grep` batch over `docs`, `internal` and `pattern`. It checked for leftover "go or dotnet" and "Go or .NET" phrasing, twins of the F8/F10 lock-files sentence, short-form config keys in the docs, and the F15 message wording. My context held the edits but not a repo-wide search for twins.
