```yaml
lens: fix-affected-set
outcome: reported
```

No findings.

I reran the search for F1's set, every file that names `board-policy` outside the run records. It covered the `.md`/`.yaml` files in `contracts/`, `internal/`, `docs/` and `pattern/`.

- **F1:** `docs/overview.md:564-565` was the only line that listed the sessions following the policy. The other hits don't list sessions or are already group-worded. `internal/heddleengine/placement-rules.md:23` says "Every role that picks…", `contracts/orchrole/orch-role.md:307` and the orch's skill list in `internal/agentconfig/template.yaml` are orch-only by design, and the `docs/overview.md:799` and `claudeengine/template.yaml:34` lines name the session-scope setting, not the policy's followers. The template lists for triage, board-tidy and raddle (lines 9, 30 and 33) match the new group wording.
- **F2, F4:** these concern a single site each, not a set.
- **F3:** this is a single-line change in the change description, and `lym loom validate-description` accepted it.

Calls made, one: `grep -rn "board-policy"` over `.md` and `.yaml` files, excluding the run records. My context had no repository-wide list of the policy's mentions.
