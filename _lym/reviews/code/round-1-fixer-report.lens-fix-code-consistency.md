```yaml
lens: fix-code-consistency
outcome: reported
```

Task: consistency check of the F1–F8 fix commits against their surroundings and the sets they had to cover.

Sets left unchecked: none for F1–F6 and F8. F7 changes a single halt message, and I ran no search for twins of it.

**LOW: F3, `internal/loomcli/darnwiring.go` (a dossier run has no red-first check).** Two places outside the change still say every `bug` entry is held by red-first, and only `wireDarn`'s docstring states the exception.
- `docs/overview.md:1889`: "For an entry labelled `bug`, its `red-first` gate entry runs `lym gate red-first` and holds the handoff…"
- `contracts/recipes/darn-recipe.yaml:139-140`: "The red-first gate holds a run whose board entry is labelled bug until a test the diff adds or changes fails on the merge base".

**LOW: F8, `internal/fabriccli/roleguard.go` (groundwork added to the bench-pair docstrings).** The twin comment and subtest name in the tests still say research or driver only.
- `internal/fabriccli/roleguard_test.go:3`: "which bench pairs a research or driver run's darn writer may add, remove and push."
- `internal/fabriccli/roleguard_test.go:428`: `t.Run("a research or driver run's darn writer adds and removes only its own bench pairs, …")`

Tool calls (6):
1. Searched the repository for the landing-line lists (Sketch line, motif run's, changed nothing), because my context held only the sites F5 named.
2. Searched for "research or driver" phrasings, because my context held only `roleguard.go`.
3. Searched for red-first docs and "one output file" variants in the stencils and specs, because my context held neither in full.
4. Searched for dossier statements in the docs, specs and `boardengine`, because my context lacked `docs/overview.md` and the specs.
5. Searched for `IsDossier`, `DossierType` and `checkDossierLabel` users, to find other callers and twins of F1 and F2.
6. Read `docs/overview.md` around its red-first and Dossier-File passages and searched it for start-guard text, because my context lacked those lines.

I created no throwaway repositories.
