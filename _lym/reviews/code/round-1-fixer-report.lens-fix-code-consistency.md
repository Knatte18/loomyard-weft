```yaml
lens: fix-code-consistency
outcome: reported
```

Task: consistency check of the change set for F1–F3, covering sibling docs, tests and cross-references.

Findings whose set I left unchecked: none. F2 has a single site; I reran the searches for F1 and F3.

no findings

- **F1:** the new sentence agrees with the guard's doc comment (non-test files only), and the `PATTERN.md` index line needs no change. The test files that import `internal/pullrequest` sit in the allowlisted caller packages, `internal/pullrequest` itself, `cmd/lym` (the guard's string constant) and `internal/testkit/ghrec`. `ghrec` is not on the import allowlist. It falls under the rule's "test fakes that serve them" wording at best, a point that predates this fix and that the new sentence does not worsen.
- **F3:** both inventory sites that mark `prkit` as `goes` now say the seed stays. `internal/testkit/prkit/doc.go` already describes the seed. The other mention, `loom-landing.md:221`, concerns `prkit.API` only.
- **F2:** there is no twin site.

No throwaway repositories created.

Tool calls:
- grep for `prkit` across `.md`, `.go` and `.yaml` files: my context showed only the sites the review named.
- grep for statements of the pull-request import rule: needed to find other copies of the F1 rule that my context lacked.
- `internal/testkit/prkit/doc.go`, the import allowlist in `cmd/lym/ghguard_test.go` and the branch diff of `doc.go`: none of these had been read.
