```yaml
lens: fix-consistency
outcome: reported
```

Checked the fix-consistency lens over the F1 change set (`burler-step-fix.md:58-61` and the `summary.md` bullet): no findings.

- The new sentences agree with the disposition order, with the `fixed-differently` report value, and with the paragraph under "What the fixer fixes" in `internal/burlerengine/doc.go`.
- They also agree with the stencil's header comment and the rubric's change-description bullet.
- The updated `summary.md` bullet matches the stencil.
- I found no twin of the old "is fixed differently, in a form the validator accepts" wording elsewhere in the repository's `.md`, `.go` or `.yaml` files (search excluded `_test.go` lines).

Tool calls:
1. Repo-wide grep for `validate-description`, "fixed differently" and the validator wording: my context only had hits under `contracts/` and the summary.
2. Read `internal/burlerengine/doc.go:165-195` and grepped that package for "change description" and `summary.md`: the grep hit showed a disposition paragraph my context lacked.
