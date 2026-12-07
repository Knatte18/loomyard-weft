```yaml
lens: fix-proposal
outcome: reported
```

Task: test whether the review's proposals for F2, F4, F5, F6 and F7, which the fixer applied as written, are themselves wrong. F1 and F3 are decision-class and were not applied, so I left them out.

no findings

- **F2:** returning `npm` from `dependencyProgram` holds up. `DependencySource.run` (`internal/farmlisten/dependencies.go:462`) uses `s.Program` when it is set, so npm on PATH is the program that runs, as the doc line says. Before the fix, an empty result made it run a program named after the row. I found no other caller that expects `""` from this kind: `language.go:335` passes the result straight through.
- **F4:** with the system-root check first, a resolved node under `/usr` or `/usr/local` now gets the system-package cause, whatever its base name. The counter-case I built is a version-manager shim placed in `/usr/local/bin`, such as `/usr/local/bin/node -> /usr/local/bin/volta-shim`. It now gets the system cause where it used to get the shim cause. The way forward is the same text in both errors, and the new doc limits the shim cause to "a program elsewhere", so the doc matches the code. That is a trade the review chose, not a defect.
- **F5:** the dropped toy cases are still covered through the shared code. `pythonimpact`'s `DeriveCards` calls `importimpact.DeriveSeeds` (`internal/pythonimpact/derive.go:49`). Its test `deriveChanges` calls `importimpact.DeriveChanges` (`internal/pythonimpact/fixture_test.go:69`). One gap is left: no remaining row passes a file seed and a name seed in the same call, which `FileAndNameSeeds_SelectTheirImporters` did. The merge there is a sort and compact of `files`, and a break in it would not land wrong code or lose data. The rubric's rule on dropped narrow tests therefore does not make it a finding.
- **F6:** after the move, the subtest builds its own root with `writeNodeDist` instead of sharing `official`, and it asserts the same entries. Nothing is lost.
- **F7:** the doc addition ("that reason calls a seed's name a module") matches the fallback text at `derive.go:124`.

Throwaway repositories created: none.

Tool calls:
- grep of `internal/pythonimpact/derive.go` and of the farmlisten dependency-program sites: my context did not show how `pythonimpact` calls the shared derivations, or where `Program` is set.
- grep of `pythonimpact` for a `deriveChanges` delegation outside its tests: the first grep found no `DeriveChanges` call in `derive.go`.
- grep of `pythonimpact` including its tests: to find which file holds the `DeriveChanges` delegation.
