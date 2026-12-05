```yaml
lens: fix-consistency
outcome: reported
```

fix-consistency: whether the round-2 fixes to the decision record agree with the sibling decisions, criteria and cross-references they touch.

1. **MEDIUM**: D3's new sentence "A file a kind covers keeps running where it runs today (D5): the kind names which code is that language's, not when the code runs."
   It contradicts the seam D3 opens with ("The row is the one place a language picks its code… a row names one kind per concern; each concern has one registry, keyed by kind").
   It also contradicts the PATTERN-language-table bullet ("code only behind a kind a row names, one registry per concern").
   As written, the `go` gate extras and plan kinds now cover code that runs in hubs whose row names `none`. The guard step and `//lym:only` markers, by contrast, run only when the row names `go`.
   So the new sentence gives the two Go kinds two meanings, and nothing in D3 separates them.
   - Evidence: D3 opening paragraph; PATTERN changes bullet `PATTERN-language-table`.
   - Evidence from the code: `owningPackageDir` in `internal/gatecli/budget.go:438-455` runs with no check of the row or scoper, and climbs past directories with no Go file.

2. **LOW**: D6's new sentence "Every non-test file that holds such a literal is a kind implementation D3 names, a site D5 gives a reading, or the exempt Go tooling."
   It omits a member of D6's own exempt set, `internal/testkit/`, which `internal/testkit/scankit/scankit.go` sits in, and that file holds a `".go"` literal.
   So the three-way list disagrees with the exempt set two sentences above it.
   - Evidence: D6 exempt set "…`internal/testkit/`, and the Go tooling named out of scope"; the grep output earlier in context lists `internal/testkit/scankit/scankit.go`.

The PATTERN-leaf-packages admission agrees in all three places: D3's last paragraph, the Constraints line and the PATTERN changes bullet. All three say langtable imports only the standard library and the YAML library, which matches D1.

Tool calls:
- One grep for the test that pins `internal/shellguard`'s import allowlist (`internal/shellguard/rows_test.go:27`). My context did not show whether the leaf entry has an enforcing test the admission's twin would need to change. It does; that is a plan matter and not a finding against the record.

No throwaway repositories created.
