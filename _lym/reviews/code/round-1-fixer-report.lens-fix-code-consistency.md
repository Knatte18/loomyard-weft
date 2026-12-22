```yaml
lens: fix-code-consistency
outcome: reported
```

**Findings whose set I left unchecked:** none. I reran the searches for F1, F2, F5 and F6 (F7's allowlist search came with F1's). I judged F3, F4 and F8 from context.

**Findings**

1. **LOW**: `pattern/PATTERN-tent-exits.md:71`, the sibling of the F6 edit at line 60.
   The fix reworded the Rule clause as a condition ("a `github` route a hub's policy adds allows no `git-receive-pack`").
   The bullet below still states the same route as existing: "the `github` route refuses their push, and their REST calls do not go through the `github-api` route."
   The shipped policy declares neither route, as the added line under `Held by` says, so no `github` route refuses that push under it.
   This is F6's premise left in the same section.

The other searches turned up nothing the fix left disagreeing:
- No current Go comment or pattern file still names the symbols F5 is about.
- The `deny_body` bullet has no twin to update.

The `githubclient` comments and `docs/overview.md:936` still say "the policy's GitHub API route" or "the policy's route". This reads as a hub's policy that has one, and the review already accepted the `overview.md` sentence, so I do not raise it.

**Tool calls** (no throwaway repository created):
- `grep` for GitHub-route wording across docs, patterns and Go: my context lacked the other mentions of F2's and F6's route.
- `grep` for the removed symbols and `tenter-network`: needed to rerun F5's set.
- `grep` for `deny_body`, the allowlist and `PATTERN-tent-exits` references: needed to rerun F1's and F7's sets.
- `grep` for restore and measurement leftovers and trusted-route mentions: my context lacked the `tenting`, `langtable` and `docs/overview.md` text.
