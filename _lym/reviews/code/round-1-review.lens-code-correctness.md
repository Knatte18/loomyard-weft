```yaml
lens: code-correctness
outcome: reported
```

Task: review the correctness of the code this diff changes. I traced by reading and executed nothing.

**Cases run**

| Function or branch | Case | Result |
|---|---|---|
| `Lint` | no extensions; no cap; text at cap, cap+1, partial over cap | correct |
| `helpCap` | `2_000`, `0x7d0`, `a, b = 1, 2`, `2*1000`, zero, two markers | correct, all refused with an error |
| `markedConstants` / `holdsMarker` | marker in a string literal, grouped const, single const | correct |
| `helpTexts` | a `Long:` file that does not parse | returns an error naming the file and line; correct |
| `helpTexts` sinks | filler function with no call the lint recognises | **wrong, F1** |
| `longOf` | `Long: help.Long` where `help.Long` is a package constant | **wrong, F1** |
| `passedTexts` | too few arguments; caller passes its own parameter | reported as partly read; correct |
| `calls` | exported method called from another package; package name differs from its directory | **wrong, F1** |
| `calls` | two same-named closures in one file | **wrong, F3** |
| `eval` | paren, `+`, number + string, `iota`, float, unknown node | correct |
| `literalText` | overflowing integer, raw string | correct (not whole) |
| `named` | parameter reassigned in the body | **wrong, F2** |
| `named` | parameter of a function not being followed | unknown; correct |
| `localValues` | `+=`, range, multi-value assign, `var x string` | correct |
| `localValues` | same name in sibling blocks or a nested closure | **wrong, F3** |
| `longest` | empty list member, number, unknown member | correct |
| `once` | self-recursive function; `f(f("x"))` | correct |
| `packageValue` | implicit const repetition | unknown; correct |
| `packageValue` | package variable reassigned elsewhere | **wrong, F2** |
| `callText` | `string(n)`, `Sprintf()`, method call, missing argument | correct |
| `callText` | callee that reassigns its parameter | **wrong, F2** |
| `onlyResult` | bare return, nested literal's return, no return | correct |
| `formatted` | `%%`, `%[2]d %[1]s`, `%6d`, missing argument, partial argument | correct |
| `formatted` | `%*d` | **wrong, F5** |
| `readTree` | root `.`, dot, underscore and testdata directories, symlink | correct |
| `packageIn`, `importedDir` | root package, nested module, package outside the tree | correct |
| `importedPath` | `/v2` path or directory name unlike the package name | unknown in `eval`, which is correct; feeds F1 through `calls` |
| `inspectScopes`, `parameterNames`, `parameterFunction`, `literalNames` | nested literals, unnamed parameters | correct |
| `TestCountRises` | absent config, other config error, non-Go row | correct |
| `testCountRises` | no parent branch; unreadable baselines | correct |
| `testCountRises` | tier dir with no readable `go.mod` | **wrong, F4** |
| `countRise` | zero count, equal, own raise, raise on a chain commit | correct |
| `checkTestCounts` after the refactor | package absent from the counts | zero count, so no rise; correct |
| Config, slug, root and gate dir, verb against gate | compared with `run.go` and `green.go` | same values; correct |
| `goModuleOf` errors, `TestCountFindingLine` | text and wrapping | correct, same line as before |
| `lintLimitsCmd` | config error, lint error, count error, both kinds of finding, clean | correct |
| Several source extensions | only the Go row takes the extras, with `.go` alone | the Go parser never sees another language |

**Findings**

- **F1. MEDIUM, design, `internal/helplint/lint.go:163` (`helpTexts`, `passedTexts`, `calls`, `longOf`).** An over-cap text can pass with no finding and no `partly_read` entry.
  - Once a literal becomes a sink, its own place is dropped. If `passedTexts` finds no call, nothing is recorded, even when the static part alone is over the cap.
  - Cases that match no call:
    - an exported method called from another package (`calls` requires `file.dir == sink.file.dir`);
    - a function used as a value (`mk := verb; mk(...)`);
    - a generic call `verb[T](...)`;
    - a package whose name differs from the last element of its import path.
  - `longOf` also drops every `X.Long` selector, including a package constant named `Long`, which no literal measures.
  - `cmd.Long = "..."` is never looked at. The package doc limits itself to literals, but the verb's Long text promises that each text not known whole is named.
  - No non-test code in `internal` or `cmd` has the assignment or the constant form today.
  - Fix: list a sink with no call found at its literal's place, measured by its static part. Skip `X.Long` only when `X` is not an imported package. Read or list `.Long` assignments.
  - Evidence: `lint.go` `helpTexts`, `longOf`, `calls`; `source.go` `importedPath`.

- **F2. MEDIUM, design, `internal/helplint/eval.go:93` (`named`).** A reassigned parameter is read as the caller's argument and marked whole.
  - Input: `func verb(long string) Command { long = long + tail; return Command{Long: long} }`, called with 1,990 bytes and a 100-byte `tail`.
  - `named` meets the parameter first and returns `at.arguments["long"]`, so the lint reads 1,990 bytes, whole. The command holds 2,090, and nothing reports it.
  - `doc.go` says a variable set in several places counts with its longest text.
  - `packageValue` has the same gap: a package variable reassigned in a function reads as its initial value, whole.
  - Fix: include `localValues` when the name is a parameter, and mark a reassigned package variable as not whole.
  - Evidence: `eval.go` `named`, `packageValue`; `doc.go`.

- **F3. LOW, design, `internal/helplint/eval.go:127` (`localValues`) and `lint.go` `calls`.** Names are matched without block scope, so a text within the cap can be reported over it.
  - `localValues` collects every assignment to the name in the whole body, nested closures included. Two sibling blocks that each declare `long :=` both get the longer text, and a long unrelated local of that name is charged to the help text.
  - `calls` matches a closure by name and file alone. Two functions in one file that each define `verb := func(...)` therefore match each other's calls, with duplicate findings, or a wrong argument when the parameter order differs.
  - The writer cannot fix such a finding by shortening the reported text.
  - Only one such closure exists in the tree today (`circling.go:687`).
  - Evidence: `eval.go` `localValues`, `lint.go` `calls`.

- **F4. LOW, design, `internal/gatecli/testcounts.go:47`.** `errNoGoModule` also hides a misconfigured hub.
  - `goModuleOf` wraps it for "neither tier0 nor tier1 declared" and also for a declared tier dir whose `go.mod` is missing, unreadable or names no module, since `ModulePath` returns `""` for all three.
  - With tier0's `dir` mistyped, or a `go.mod` broken mid-edit, the verb answers `ok: true` and says nothing, while a tier run logs a warning.
  - The change description says a count that cannot be read is an error in the verb.
  - Fix: stay silent only when no `go.mod` exists, and return the other cases as errors.
  - Evidence: `gomodule.go` `goModuleOf`, `impactset/modulepath.go` `ModulePath`.

- **F5. NIT, design, `internal/helplint/eval.go:16` (`formatVerb`).** `%*d` does not match the pattern. It stays as three literal bytes, consumes no argument, shifts the later ones, and the text is still marked whole. Fix: match `*` and mark the text not whole.

**Tool calls**

- One combined search and read: the Go row's source extensions, how `run.go` and `green.go` set the slug and gate directory, `commentLintExtensionsSource`, and closures or constants that take or are named `Long`. My context held only the grep lines for these, not their bodies.

No throwaway repository was created.
