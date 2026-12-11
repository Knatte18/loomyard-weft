```yaml
lens: leanness
outcome: reported
```

Lens: leanness. I looked for content in `decision-record.md` and `support-log.md` that should be cut or moved, with a few other issues I noticed. I made no tool calls.

**Findings**

1. **LOW — Goal vs Scope "In": the work list is said twice.**
   - The Goal's bullets list the deliverables (the docs section, `account_dir`, credentials, the budget alert, the Slack budget, creel, selfreport). Scope "In" repeats almost the same list, item for item.
   - Fix: keep the Goal to the outcome ("no tented agent can send the source out in bulk; research keeps the code and the web"). Let Scope "In" carry the list.

2. **LOW — Constraints: one tenter fact supports no decision here.**
   - "A trusted route's `authorization_tokens` file is read at each request, so a token Claude Code renews outside the tent is accepted at once" concerns token renewal, which Scope sends to `tented-token-expiry-restart`. No decision relies on it.
   - Fix: move it to the support log, or cut it.

3. **LOW — Constraints: the pusher's push URL is a "no change needed" fact.**
   - "The repository config the unconfined pusher reads … is already a path no tent may write" justifies why the design adds nothing. That is deliberation, and the plan writer has nothing to do with it.
   - Completeness check: it does state an invariant the design depends on. So it can stay, but as one line, not as justification prose.

4. **LOW — Constraints: PATTERN lines that only restate a decision.**
   - The `PATTERN-closed-area`, `PATTERN-agent-addressing`, `PATTERN-daemon-wakeups` and `PATTERN-refusal-way-forward` bullets each repeat what a decision already says (e.g. "D6 runs in the prime dobby"; "every refusal in D2, D4…").
   - Two bullets carry real requirements and should stay: `PATTERN-lym-files` (named only by `lymdirs`) and `PATTERN-config-key-names` (rendered through configengine's helper).
   - Fix: trim the restating ones to the entry name, or drop them.

5. **LOW — Auto-mode assumptions repeats decisions and the ledger.**
   - Each bullet restates a pick already stated in its decision (D1, D8, D9, D4) and again in ledger Q2, Q3, Q5, Q8, Q9.
   - The one real assumption is "the starting budgets are unmeasured values for the `lyt` trial to tune". The other bullets could be one line: "D1, D4, D8 and D9 rest on auto-picks; see the support log."

6. **LOW — D1 "setup steps" mixes steps with facts.**
   - Two bullets under "The setup steps" are not steps: "What each budget bounds…" and "Gates read the same `_tenter/`…". They are doc statements.
   - Fix: put them under a "the doc also states" lead-in, so the acceptance criterion's "each D1 setup step" covers the right list.

7. **LOW — D1 Bound: the web_search/web_fetch line partly argues a choice.**
   - The two sentences on `web_search` vs `web_fetch` argue against the rejected alternative, which the support log already records.
   - Completeness check: the stated reach ("web_search allowed, web_fetch and MCP refused") is a requirement and stays. Only the "because" clause could move.

8. **LOW — Notes for the plan writer repeats `relevant.md`.**
   - The `tenting.PolicyFingerprint` / `tenting.DeclaredPlaceholders` hint repeats `relevant.md`'s `internal/tenting/tenting.go` line.
   - Keep the `PATTERN-tent-exits` background-file note.

**Other issues noticed (outside the lens)**

9. **MEDIUM — Open risks #2 defers a research question.**
   - Whether Claude Code needs endpoints beyond `POST /v1/messages` and `count_tokens` is a fact the design rests on, and it is left for the `lyt` trial to find. The rubric's "deferred research question" rule may flag it.
   - Fix: pin it to tenter's `lym-agent-attacks` live run report, or state why that is evidence enough.

10. **LOW — Constraints: one tool fact is unpinned.**
   - "git 2.31 and later reads `GIT_CONFIG_COUNT`" names no source. Cite git's release notes or git-config(1).

11. **LOW — Formatting: many record lines run past 120 characters.**
   - About thirty lines run past 120 characters, most in Constraints and Acceptance criteria. This breaks the line-length rule the prose skill sets.

Tool calls made: none.
