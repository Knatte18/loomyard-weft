```yaml
lens: fix-code-consistency
outcome: reported
```

Task: fix-code-consistency check of the F1 and F2 change set.

Sets left unchecked: none.

no findings

- F1: the rewritten `compile` comment agrees with the package doc (`lymbin.go:8`), the test's failure message (`lymbin_integration_test.go:118`), summary lines 5 and 13 and the message of commit `6aa572f10`. The repository search for stamping text found no other site that states why lymbin's build cost differs by host.
- F2: the search of `_lym/landing` found no remaining "uncounted" or "counts and another does not" wording. Line 7 now agrees with line 13.

Tool calls:
1. Grep of the repository (Go, Markdown, YAML) for `buildvcs` and stamping text, to find twin statements elsewhere, which my context did not show.
2. Grep of `_lym/landing` for the old claim, plus `git log -1` on `6aa572f10`: my context held only that commit's subject, not its body.
