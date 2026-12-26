```yaml
lens: fix-code-correctness
outcome: reported
```

Task: check the correctness of the code the round-1 fix changed.

I found no wrong result, broken caller or test that passes with its defect in place. There is one LOW.

**LOW: the wording for card targets under a C# or Python plan** (`cardTargetFiles` and `withCardInputTiers` comments in `internal/gatecli/tierlanguage.go`; the `--card` paragraph in `internal/gatecli/doc.go`)

- A member glyph such as `Lib#Circle.Area` or `shapes.circle#Circle.area` has no directory at all. Quarry's `Glyph.UnitPath` returns `("", false)` for CSharp and Python (`quarry@v0.8.0/glyph/unitpath.go:26-27`).
- So `refUnit` fails, `RefScope` returns `ok` false, and the target becomes `unknown`. Every such card then runs whole each tier of another row than the plan's that declares `input_paths`.
- That errs on the safe side. But `cardTargetFiles` says `unknown` is "a target whose directory cannot be read", and says a target with no file "counts for every regular file directly in its directory".
- `doc.go` says the call reads "every file of a named symbol's package directory" and leaves out the run-whole case, which `docs/languages.md` does state.

The review's F2 `fix` asked for the run-whole case only when the directory cannot be read. The code also applies it when there is no directory, which the fixer-report could note.

Tool calls:
1. One Bash call that read `hasFileExtension` in `internal/planparser` and `UnitPath` in quarry, neither of which was in my context.
