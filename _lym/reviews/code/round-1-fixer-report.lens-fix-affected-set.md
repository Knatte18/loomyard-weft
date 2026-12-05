```yaml
lens: fix-affected-set
outcome: reported
```

Task: check, through the fix-affected-set lens, that each set-premised fix covers every member.

Findings left unchecked: none. I reran the searches for F1, F2, F3, F4, F6 and F7, and the open-questions list F1 touched. F3 I checked against the run1/run2 diff already in context. F6 I checked against the `runDomain` rules in `toolchain/main.go`. F5 and NIT1 each have a single site.

- **LOW**, F7 twin: `docs/research/platform/landlock-trials/failure-modes/main.go:7`, "It also lists which rights and scopes beyond ABI 9 the kernel knows."
  - The report sentence was narrowed to the bits tried (filesystem bits 17 to 23 and 63, scope bits 2 to 5), but this header still claims the program lists which rights and scopes beyond ABI 9 the kernel knows.
  - Evidence: the `rights-beyond-abi-9` case loops only `bit := 17; bit < 24` and `bit := 2; bit < 6`, then tries bit 63.
  - The fix did not edit this file, and the change is comment-only, so the recorded runs' behaviour would be unaffected.

All other members agree with the fix. The `detach-client -E` claims, open-questions lists, "no lym production code" wording, run-difference lists, missing-path row and grant list showed no stale sibling in the searched files.

Tool calls:
- A grep of `docs/` and `_lym/landing` for `detach-client` and client-domain wording: my context did not show whether other files carry the F1 claim.
- A grep of the report, the trial directory, the research index and `_lym/landing` for the F2, F3, F4, F6, F7 and open-question phrases: my context had no post-edit search for siblings.

I created no throwaway repositories and committed nothing.
