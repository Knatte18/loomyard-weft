```yaml
lens: fix-code-correctness
outcome: reported
```

Task: check the correctness of the code the fix changed (`fix-code-correctness`).

no findings

- **`RenameCheckNotice`:** a tool, no check and the pair `sub#Foo -> plan:sub#Bar` gives the warning. Checks set, no tool, a file-only pair or nil cards give an empty string.
- **`renameCheckWarnings`:** it matches a batch by its first card's number, as `batchSlugFor` does, and returns nil when nothing matches. In `begin-batch`, `ownerlessRunWarnings` therefore behaves as before when no warning is due.
- **`recover-batch`:** the warning reaches the running, terminal and batch-failed envelopes. The early re-checked return starts no strand. The other refusals carry no warning, and the fix did not require them to.
- **Weaver `runBatch`:** the notice is logged after the check passes and before any strand starts.
- **`TestRenameCheckNotice`:** the positive row failed with the function broken, as shown in the red-check. The `ChecksSet` and `NoTool` rows each depend on their own half of the guard.

No further tool calls, and no throwaway repositories created.
