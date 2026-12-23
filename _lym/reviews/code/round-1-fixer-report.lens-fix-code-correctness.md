```yaml
lens: fix-code-correctness
outcome: reported
```

Task: I checked the correctness of the code this fix round changed (lens fix-code-correctness).

I found no wrong result on the main paths and no broken caller. I found two LOW issues; neither was run, both come from reading the code.

1. **LOW**, `internal/helplint/lint_test.go`, new row "a package constant named Long, an assigned field and a filler with no call".
   - **Problem:** the widened pre-filter in `helpTexts` (`bytes.Contains(file.data, "."+longField)`) has no test that would fail without it.
   - **Evidence:** the row's `a.go` holds `Long:` (`Command{Long: long + ...}`, `Command{Long: n.Long}`), so it is parsed under the old `Long:`-only condition too. Reverting that half leaves the row passing, while a file that only does `c.Long = "..."` would again be dropped silently. The red checks did not break this line.
   - **Possible fix:** move the `set` function with its assignments into a second file that has no `Long:`.

2. **LOW**, `internal/helplint/lint.go`, `calls`, the function-literal branch and its comment "The variable that holds a literal is known only inside the function that declares it".
   - **Problem:** `outermost` is the function around the literal, which is not necessarily the one that declares the variable.
   - **Case:** a package-level `var verb func(string) Command`, set with `verb = func(long string) Command {...}` inside `init` and called elsewhere in the same file. `literalNames` accepts any `AssignStmt`, so this is a sink.
   - **Effect:** the calls outside `init` are now rejected. The fallback measures the parameter as unknown, so an over-cap argument shows only as `partly_read` instead of a finding. The text is still listed, so nothing is silent. I did not check whether the tree uses this form.

Tool calls:
- One `grep` for `goModuleOf(` callers and for tests asserting "no Go module is known", because my context did not show them. There are two callers and no such assertion.

I created no throwaway repositories.
