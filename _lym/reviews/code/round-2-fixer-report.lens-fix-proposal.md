```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the fixer's as-proposed changes for F24, F25 and F26 through the fix-proposal lens.

No findings.

- **F24:** `LandKey` is exported from `samplerengine`, and `loomcli` already imports that package. The `Categories` map key and the `key ==` comparison now share one constant. The `yaml:"land"` tag stays as the review said. The remaining `"land"` literals in tests (`configreg_test.go`, `wiring_darn_test.go`, `samplerrecipe_test.go`) pin the key's public value, so they are not stale copies.
- **F25:** The moved rows run in `TestFile` at tier1 over the real origin read, and the unreadable-origin row exercises the real `ls-remote` error. The fixer's red-check broke `Stands` and the gate reported two rows failing (`AGoneBranchWhosePullRequestClosed` and `AnUnreadablePullRequestIsNoAnswer`). The rows no longer run at tier0, but that is only a lost narrow test, not a case left uncaught.
- **F26:** The new summary text matches the ruling and the code facts the review cites. `lym loom validate-description` passed, and the Door and Blast radius lines are untouched.

I made no further tool calls and created no throwaway repositories.
