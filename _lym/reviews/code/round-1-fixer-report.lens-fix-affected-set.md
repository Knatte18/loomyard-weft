```yaml
lens: fix-affected-set
outcome: reported
```

Task: fix-affected-set check of the F2–F5 changes.

Unchecked: none. F4 has a single site, so there was no set to search; F1 is a decision-class finding and not part of the change set.

**no findings**

- **F2 (claims of network freedom):** the header line and the local's name are changed. `internal/gitkit/doc.go:38`, `hermetic.go:21` and `PATTERN-test-isolation.md:12` still say a hosted origin fails at once, which is not true of a plain `http://` host. The review judged the godoc wording correct, and that residue depends on the pending F1 ruling, so I did not count it.
- **F3 ("for every test"):** the search found no other universal claim about the transport or prompt refusal.
- **F5 ("every credential prompt"):** all sites the search found are narrowed: `doc.go:37`, `hermetic.go:20` and `PATTERN-test-isolation.md:10`.

Tool calls, each needed because my context held no repo-wide search for these keys or the committed diff:
1. `git grep` for network-freedom claims: failed on a bad pathspec, read nothing.
2. `git grep` for credential-prompt claims: failed the same way.
3. `git grep` for universal claims plus `git log -2 -p`: the grep failed; the log showed the two fix commits.
4. `git grep` for network-freedom claims, rerun for F2.
5. `git grep` for credential-prompt claims, rerun for F5.
6. `git grep` for universal claims, rerun for F3 (output limited to 40 lines).
