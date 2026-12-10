---
round: 1
focus:
  - "internal/shuttleengine/claudeengine/scope.go resolveSessionScope: the goal says every run session; the code applies the git-status and agent-type cuts to every session whose role is not the orch, which includes the board session and opened sessions. Settle whether that reach matches the answer key, and whether the orch exemption is stated or implied there."
  - "template.yaml agents_off lists claude, claude-code-guide, Explore, Plan and statusline-setup: check that no role, stencil or skill a non-orch session loads asks for one of these types (contracts/stencils/engine/claude/*.md name general-purpose and fork only). Also settle whether denying the catch-all `claude` type leaves the fork and general-purpose launches those stencils rely on unaffected."
  - "Config reach: agents_off ships only in template.yaml. Settle whether an existing hub's claude.yaml without the key silently denies nothing, and whether the change description and docs claim the cut is in place for every hub."
  - "scopePermissions.Deny has no omitempty, and Permissions is set only when AgentsOff is non-empty: check that an empty list can never serialize as an empty deny array, and that the --settings permissions layer joins the other layers' deny lists rather than replacing them, as the field comment claims."
  - "Tests: scope_test.go swapped a no-tool-denied assertion for a DeepEqual on the shipped list (commit 27ec0607c). Check that the doc comment of TestSessionScope_ReachesWrittenSettings still matches its assertions (includeGitInstructions is not asserted there), and that the new WriterWithNoAgentTypeOff case earns its place under test economy."
  - "Docs and comments: the report outcome, docs/research/README.md, docs/overview.md, doc.go, the scope.go file header and the template enabled comment all restate the same rule. Check that they agree on the orch exemption and the agents_off name, and that the report's rank-3 and rank-9 risk columns still read correctly now that both are marked made."
---

The diff is small and confined to the claudeengine session scope, its test, the shipped template and three docs.
The open questions are reach (which sessions, which hubs), the safety of the chosen type list, and whether the docs and tests agree with the code.
