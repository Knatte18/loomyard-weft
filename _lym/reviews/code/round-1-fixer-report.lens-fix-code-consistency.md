```yaml
lens: fix-code-consistency
outcome: reported
```

Task: check the F1–F3 fixes for agreement with their callers, tests, docs and twin statements.

Findings whose set I left unchecked: none.

no findings

- F1: the added Info line agrees with the `warnChangedStencils` docstring and with `internal/loomcli/doc.go:164-169`, which promise no notice to the parent for update-only changes.
- F2: the new help text agrees with the `ByHand` and `ChangedPins` comments in `internal/stencilstore/pins.go`. `docs/overview.md:1818-1819` makes no claim about removed copies that the text would contradict.
- F3: the comment agrees with `docs/overview.md:1828-1830`. The search turned up no other list of the verbs with no specs pass.

Tool calls:
1. Grep of `docs`, `internal`, `cmd` and `contracts` for the stencil-change and specs-pass wording: my context held only narrower greps.
2. Read of `start.go` and `doc.go` spans and a grep of the docs: my context did not hold the start help or the package doc.
3. Read of `docs/overview.md:1812-1835`: my context did not hold that section.

I created no throwaway repositories and changed nothing.
