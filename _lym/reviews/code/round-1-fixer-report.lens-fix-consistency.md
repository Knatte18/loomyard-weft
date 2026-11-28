```yaml
lens: fix-consistency
outcome: reported
```

Task: fix-consistency check of the change set (commits d4dc2b048 and 3da0c6500).

No findings.

- The phrase "every credential prompt git or an askpass helper makes" matches in `internal/gitkit/hermetic.go:20`, `internal/gitkit/doc.go:37` and `pattern/PATTERN-test-isolation.md:10`.
- The `promptlessNetworkFreeEnv` rename left no stale reference in the searched code and rule docs.
- The header names the https, ssh and git transports, while the godoc, `doc.go` and the PATTERN bullet name https and ssh. All of these statements are true, and the review asked to keep that godoc wording, so I do not count it as a finding.

Tool calls:
- `git grep` over the whole tree except `_lym`: looked for twins beyond the parent's narrower pattern. The first try failed on pathspec syntax.
- The same search rerun with a valid pathspec: the output was too large to use.
- A narrowed `git grep` over code and rule docs: my context did not show whether those variables or the old name appear elsewhere. The only match outside the excluded files was the PATTERN bullet.
