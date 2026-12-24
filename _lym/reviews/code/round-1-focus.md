---
round: 1
focus:
  - "For each raw push the diff marks with RawPushOwner, trace who can receive the text and whether a lym verb already does that step (prime code branch push, remote branch delete, archive tag push, pre-rename tag move, leftover archive steps). The decision record asks for the verb where one exists and the owner clause only where none does."
  - "Search beyond the diff for refusals, notices and ways forward that still tell a guarded agent to push without naming a verb or an owner, including prose such as 'then push' (for example internal/landingshed/finalize_dirtyparent.go), skills, stencils and specs, and texts that build the command from parts."
  - "Check the RawPushOwner wording against who is really refused: compare internal/shellguard/push.go and the AllowPush decision in internal/shuttlecli/run.go with its claim about every agent session that is no orch, and with what it says such a session does next."
  - "Read each changed message as the whole rendered string: whether the clause sits right after the command it governs, whether it still parses where the command is followed by conditions or further steps, and how multi-step ways forward read for the lym or git steps around the push."
  - "Compare the new bullet in pattern/PATTERN-refusal-way-forward.md with the entry's stated module binding, its closed list of denied forms and the packages the diff changed (runpusher among them)."
  - "Check which changed messages have a test that asserts the new text (destroy.go, remoteleftover.go, cleanupremotewarp.go, parentseams.go among them), including tests in slower tiers that may still assert the old text."
---

Seed focus drawn from the decision record and the single commit in the reviewed range.
