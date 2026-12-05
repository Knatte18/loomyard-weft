```yaml
lens: fix-affected-set
outcome: reported
```

Task: check that the F1 and F2 fixes cover every site in their sets.

No findings.

- F2 (overclaim about what crosses into the area): the grep for the claim's phrasings over `*.go` and `*.md`, excluding `_lym`, `.lym` and `.scratch`, found only the two sites the fixer changed, `internal/areaengine/doc.go:33` and `docs/overview.md:1072`. No other site states the absolute.
- F1 (vacuous descriptor check): the only `/proc/<pid>/fd` link reader among the tests is the one in `internal/areacli/area_test.go`, which the fixer changed. `internal/areaengine/restrict_linux_test.go:77` tests `Restrict` through a write that must answer EBADF, so it does not compare link targets. The review accepted it as a separate tier-1 test, so the F1 premise does not reach it.

Unverified: whether `TestArea` fails with the strengthened check once `closeInheritedDescriptors` is removed. `TestArea` skips on the farm host (Landlock ABI 3), so I could not run it.

Throwaway repositories created: none.

Tool calls:
1. Grepped `*.go` and `*.md` for the F2 claim's phrasings, since my context held only the two sites the review named.
2. Grepped the `*_test.go` files for `os.Readlink` and `/fd/*`, to find any other test that reads descriptor links (F1's set).
