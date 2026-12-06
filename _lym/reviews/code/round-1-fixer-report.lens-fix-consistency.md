```yaml
lens: fix-consistency
outcome: reported
```

No findings.

Task: check the fix-consistency lens on the one-line doc addition at `docs/reference/claude-accounts.md:170`.

- The new line agrees with the `template.yaml:27` wording ("lifted once its five-hour reading has reset since it was taken").
- It agrees with the following sentence, "A window whose reading has reset reads fresh".
- The other `fallback_cap` mentions are `claude-accounts.md:237`, `overview.md:537` and `pacing.go`. They only list the key or declare it, and make no unconditional claim.

Tool calls (1):
1. `grep -rn "fallback_cap"` over the markdown, YAML and Go files. My context had no other mention of the key, so I couldn't check for a twin that still states the cap as unconditional.

I created no throwaway repositories.
