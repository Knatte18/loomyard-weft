```yaml
lens: fix-consistency
outcome: reported
```

Task: fix-consistency check of the change set.

**Findings**

1. **LOW.** Changed text: `internal/autonomyengine/answerer.go#relayAnswer`. A reply creel refuses now hands the question on, but the lists of hand-on causes elsewhere leave that cause out.
   - `internal/autonomyengine/doc.go` says "Other ends send the question to the orch … They are an escalate, a level changed meanwhile, a verdict that does not read past the deadline, and a deadline past." It reads as a complete list and is now stale.
   - `_lym/landing/summary.md`, "## The answerer", lists "An escalate, a verdict that does not read once the deadline passed, and a deadline past", also without the refusal.
   - `docs/overview.md`, the answerer paragraph ("It hands the question on to the orch through its mail, with the reason, when …"), omits it too.

I found no other disagreement. I checked the new `read-only` requirement against `PATTERN-engine-parity`, the parity and manifest texts, and the codex and shellguard docs. I also checked the new chase closing stencils and the gate-hold, question and Slack wording against the sibling stencils and the orch role.

Throwaway repositories: none created.

Tool calls:
1. Read the middle of `internal/autonomyengine/doc.go` and grepped docs and `PATTERN` for requirement wording, because my context held only a few matched lines of these.
2. Grepped `contracts/orchrole`, the autonomy stencils and `shellguard/doc.go` for level, knock-off and redirect wording, because my context did not hold these files.
