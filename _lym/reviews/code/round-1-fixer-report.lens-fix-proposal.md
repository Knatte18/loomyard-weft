```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the review proposals that the fix carried out as proposed.

Checked as proposed: F2, F3, F4, F5, F6, F7 and F8.

**LOW: F3's split treats every `ok: false` envelope as "not recorded", which is not always true**
- **Changed text:** `internal/relayengine/decision.go`, `recordDecision`. It keeps "lym did not record the answerer's decision (%v)" for every refusal. The comment "A call that ended without an answer may have recorded the decision" implies a refused call did not.
- **Case:** `decision add` appends the entry and then `deps.commit()` fails.
  - `internal/loomcli/decision.go:1047-1049` returns `ok: false` with "the entry is appended but the commit failed: …" and does not restore the record.
  - The orch then reads "lym did not record the answerer's decision (… the entry is appended but the commit failed …)", which contradicts itself. The working record holds the entry, so an orch that records it again duplicates it, which is the harm F3 set out to stop.
  - The post-commit refusals under `rowWritten` (`decision.go:1057-1064`) are also `ok: false` after the append.
- **Mitigation:** the quoted error text says the entry is appended, so a careful reader can see it.

No findings on the other proposals.

Tool calls (2):
- `grep` of `internal/loomcli/decision.go` for failures after the append: my context held no span of the verb's append and commit path.
- `sed` of `decision.go` lines 790-815 and 1046-1070: to confirm whether a failed commit restores the record.
