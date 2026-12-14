```yaml
lens: fix-code-consistency
outcome: reported
```

Task: consistency check of the F1 (overview) and F2 (test) fixes against their surroundings.

Sets left unchecked: none. I searched F1's set (descriptions of the shipped policy's reach) and F2's set (`hub_dir` derivations in code and tests).

**LOW**: `docs/overview.md`, the F1 sentence in the agent-policy paragraph ("the hub directory that holds those checkouts, granted `[read]` alone, / so a session reads the prime's and every other worktree's files, / the lym binary's directory,")
- **Problem:** the fix put a "so a session reads …" clause in the middle of the comma list of filled placeholders. The items after it now read as more things the session reads: "reads the prime's and every other worktree's files, the lym binary's directory, `git_shim_dir`, …".
- **Evidence:** `internal/tenting/agentpolicy/grants.yaml:194-197` grants `${lym_bin_dir}` `[exec]` alone, so that reading is false.
- **Possible change:** move the consequence out of the list into its own sentence, or drop it and keep "granted `[read]` alone".

I found nothing for F2. The `"hub"` stand-in now comes from the fixture's own hub directory. The tier 1 test already asserts `hub_dir` against `h.Path` (`internal/tenting/agentpolicy_hub_linux_test.go:72`).

Tool calls:
1. Grep over `.md`, `.go` and `.yaml` files for other descriptions of the policy's reach; my context held only the files the fixer had read.
2. Grep for hub-directory derivations and `hub_dir` uses; other code and tests were not in my context.
3. Read `internal/shuttleengine/tenterreach.go:95-132` and grepped for narrower-reach wording; the second search's hit in that file was not in my context.

I created no throwaway repository.
