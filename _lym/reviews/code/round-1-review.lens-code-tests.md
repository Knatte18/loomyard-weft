```yaml
lens: code-tests
outcome: reported
```

Task: code-tests lens. For each critical behaviour the diff adds or fixes, find the test that would fail if it broke, and flag narrow tests the diff adds.

**Per critical behaviour, the test that pins it:**

- **Bounded read rule in `weaver-template-batch.md` step 2 and `webster-body-implementer.md` (header and step 2).** No test, and none is needed. This is a stencil's static prose, which the lens exempts. The diff adds or changes no template marker (`{{...}}`) in either stencil, so the stencils' existing render tests are unaffected. Those are `internal/websterengine/template_test.go` and `internal/weaverengine/render_test.go`.
- **The `account-dir-trials/` entry in the fslink allowlist (`internal/fslink/linkcalls_enforcement_test.go:29`).** Pinned by the link-call guard test in that file. Two checks would catch a break:
  - The tree scan fails on the unallowed `os.Symlink` calls at `docs/research/platform/account-dir-trials/session/main.go:1256` and `grants/main.go:220` if the entry is dropped.
  - The stale-entry check on the allowlist fails if the entry stops matching anything.
- **The `account-dir-trials/` entry in the lymcwd allowlist (`internal/lymcwd/enforcement_test.go:126-129`).** Pinned by `TestEnforcement` (`//lym:guard`) in that file. Its tree scan catches a dropped entry: `os.Getwd` sits at `session/main.go:176` and `grants/main.go:138`, and `--show-toplevel` at `run.sh:24`. `allow.RequireNoStale(t)` at `internal/lymcwd/enforcement_test.go`, in the tree-scan subtest, catches an entry that stops matching.

**Narrow tests the diff adds:** none. The diff adds no test function, only allowlist rows inside existing guard tests.

**Findings:** none.

Tool calls: none. My inherited context already held the stencils, both enforcement test files, the trial sources and the diff.

No throwaway repositories created.
