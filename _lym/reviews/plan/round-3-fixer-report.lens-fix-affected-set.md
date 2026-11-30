```yaml
lens: fix-affected-set
outcome: reported
```

Lens: fix-affected-set. For each finding whose premise is a set, I reran its search and checked that the fix covers every member.

Unchecked findings: none.

- **F26** (the sites that depend on `leaveLymsIgnoredFiles` writing `.vscode/` files):
  - The fixture has two callers. One is the `IgnoredFilesBesideTheOnesLymWrites` row at `clone_singlerepo_integration_test.go:380-383`, which card 2 now edits and lists under **Edit:**.
  - The other is `ResetProceedsOverTheIgnoredFilesLymWrites` at `:491`. Once the fixture stops writing `.vscode/settings.json` and `tasks.json`, `.vscode/` holds nothing. It lists no ignored entry, so that subtest still passes unchanged.
  - Elsewhere in fabricengine's tests, `.vscode` appears only in `gitexclude_integration_test.go` and `verbs_regenerate_integration_test.go`. Neither asserts on clone work: the first tests the exclude line, and the second moves to ideengine in card 2.
  - The fix covers every member.
- **F27** (the facts cards 2 and 3 left open):
  - Searching both cards for "Unverified", "if none" and "whether" leaves only `03-fabric-test-imports.md:94` and `02-workspace-builder-seam.md:186`.
  - Both name what the review's own fix keeps unverified: that the clone gets past the tracked directory, and the red-checks. Neither leaves a fact for the implementer to find out.
  - No fallback sentence remains. The four card-2 facts at old lines 171, 177, 189 and 191 are all answered.

No findings.

Tool calls:
1. One grep/sed command. It read the second caller of `leaveLymsIgnoredFiles`, every `.vscode` use in fabricengine's tests, and the remaining "Unverified", "if none" and "whether" sentences in cards 2 and 3. My context had the fixture and the row but not the other caller or the full `.vscode` and "Unverified" sets.
