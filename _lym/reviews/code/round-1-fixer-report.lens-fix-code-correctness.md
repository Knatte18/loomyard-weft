```yaml
lens: fix-code-correctness
outcome: reported
```

My task: check that the code the fix changed is correct (the fix-code-correctness lens).

no findings

I traced these:
- `makeChangeList` (`internal/darnengine/spec.go`):
  - An ungated writer reads `make-change`, `measurements`, `docs-and-commits`. A gated writer gets `names[0]` swapped for the gated fragment, so the order is unchanged.
  - A failed read of any of the three, or a failed fill, still returns an error that `DarnTable` wraps.
  - The one caller, `DarnTable`, matches the new two-argument signature.
  - No stencil still reads `.measurements`, so dropping it from the fill map leaves no marker unfilled.
- `ConditionalPassageStencils`: its caller, the preflight in `internal/loomcli/darnwiring.go`, builds a table before the loop. That build now reads `darn-fragment-measurements` for every writer, so a missing file is still refused.
- `passages.go`: the deleted symbols have no remaining users, and `slices` and `boardengine` are still imported for `onlyWritesReport` and `typeLabels`. The gate passed.
- Tests: the rewritten `TestDarnSpec` row failed with the fragment taken out of the list, so it catches the F1 defect.

Tool calls:
1. One command that read the preflight loop in `darnwiring.go`, listed the files the two fix commits changed, and searched for `.measurements` markers. My context had only the grep hit for the loop, and no search for leftover markers after the edit.

I created no throwaway repository.
