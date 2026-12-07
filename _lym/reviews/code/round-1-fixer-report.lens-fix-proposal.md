```yaml
lens: fix-proposal
outcome: reported
```

Task: fix-proposal lens, challenging the review's proposed changes for F1, F2 and F3.

no findings

- **F1:** collecting every local name and matching bare identifiers under a dot import holds up. The one false positive I could build needs a file that dot-imports quarry's `glyph` and also declares or keys a field named `CSharp` or `Python`. The scan would then fail loudly, and no production code is shown doing this, so I do not count it.
- **F2:** "a member" agrees with the re-sign rule reading only the plan kind's `ResignsMembers`.
- **F3:** `loom` fits the one-word rule the validator enforces. It does not name the lens layer, but that change only adds a set, and no single word clearly covers both better.

Tool calls:
- grep for "blast radius" under `internal`: my context lacked the validator's rule for that line.

I created no throwaway repositories.
