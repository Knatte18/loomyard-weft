```yaml
lens: fix-affected-set
outcome: reported
```

Lens fix-affected-set: two findings turn on a set, F2 (the dropped record fields) and F3 (the dropped rows). I found no gaps in either.

No findings.

- **F2, record fields:** the review named three dropped fields (`Command`, `RunDir`, `Discovered`). The fix now checks all three, beside `Outcome`, `Passed`, `Failed` and `Failures`, in the package test.
  - The one sibling .NET farm test, the umask test, checks only `Host`, `Passed` and `Failed`. It did so at the base too, so the fix left nothing behind there.
  - I did not check `Skipped`, which was not in the review's set.
- **F3, dropped rows:** the review names one row, the pytest no-JUnit row, and the fix restored it. The other dropped rows are the farm-refusal row and the low-free-space row. The review ruled their risk covered elsewhere, and the fix did not touch them. I did not re-verify that ruling.
- **F1 and F4:** neither premise is a set, so I ran no search for them.

Further tool calls (1 of 6):
1. I ran `sed -n 20,60p` on `internal/gatecli/farmdotnetumask_integration_linux_test.go` and `git diff --stat` over `internal/gatecli`. My context lacked the umask test's record assertions and the full list of files the change touched.

No throwaway repositories created.
