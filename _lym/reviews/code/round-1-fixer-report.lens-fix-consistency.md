```yaml
lens: fix-consistency
outcome: reported
```

Task: fix-consistency check of the F1–F4 change set against its surroundings.

no findings

- **F1:** the narrowed stencil sentence and the carried-program bullet agree with each other, and with the comments in `farmdoc.go` and `farmroute.go` that the search matched.
- **F2:** the search found no remaining reference to `dotnetProgram` outside test files, and the earlier `.go` grep showed none in tests. The farm packages' non-test program literals the parent's greps surfaced (`golang.go`, `dotnet.go`, `farmlisten/language.go`) now all use `Program()`. The doc comment on `Program()` is still accurate.
- **F3, F4:** the `farmPrograms` doc comment still holds, and the renamed test row's name matches its config, input and expected result.

Tool calls:
1. `git grep` for `dotnetProgram` and the tool-skip wording outside test files, to find twins in docs and comments that my context did not show.
