```yaml
lens: code-affected-set
outcome: reported
```

Task: trace what the diff changes to everything outside its lines that calls, reads or asserts it (lens code-affected-set).

**Affected set, per change**

| Change | Set found | State |
|---|---|---|
| `DefaultRate` removed | `git grep` finds no reference left in code, docs or help | covered |
| `MeasuredRate` takes a `Round` | `cli.go:252` and `rate_test.go:48`, the only callers | covered |
| `measuredRate` (cli) takes a `Round` | `divide` in `cli.go`, the only caller | covered |
| `Round.Rate` added | Set in all three `Rounds` rows, read by the help and the fallback. `RoundNamed` copies it, and `--model`/`--target` overrides keep it. | covered |
| Short round's default rate, 1.25 to 2.3 | The integration test's default-rate case is updated. Its later cases use the measured rate or `--rate 1.25`, so they are unaffected. The coordinator spec quotes no rate. | covered |
| `rate_from` text, "the default: ..." | No test or doc asserts it, and it still holds | covered |
| `divide --help` text and columns | The coordinator spec (line 19) sends readers there for model and effort, which are still printed. No test asserts the layout. | covered |
| `points` marker in `rewrite-template-worker` | Filled only by `Divide`, and registered in `stencils.go:1422`. No doc lists this stencil's markers. | covered |
| Longer worker prompt | `check.go:93` finds a worker by the prompt's first line, which is unchanged. The lead copies `prompt` word for word. | covered |
| Plan file shape and measurements record | Unchanged | covered |
| Overview and package docs | `docs/overview.md:1111-1116` says sizing uses stored peaks and names no default, so it is still true. `doc.go` is updated. | covered |

**Rubric sections**
- **Stencil wording:** no existing line of the stencil is dropped or weakened. The closing report format, `<path>:<line>: <what differs>`, still has room for the quoted line that point 5 asks for.
- **Repository rules:** the stencil is still read through `stencilstore`, and the points name no engine's tool.
- **Declared PATTERN changes:** none declared, none needed.
- **Commit message:** it matches the diff, and has no `Pattern-Departure:` trailer and needs none.

**Findings:** none.

**Tool calls**
1. One search for "default rate", "context rate" and `FillOptional` wording, for `DefaultRate`, for other users of `rewriteengine`, and for the prompt matching in `check.go`. My context lacked `check.go` and a repository-wide check for stale references.

No throwaway repository was created.
