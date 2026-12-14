```yaml
lens: code-scope
outcome: reported
```

Task: the code-scope lens. I traced each change in the diff to the goal points it builds, and checked each goal point for changes that build it.

**Decisions.** The record's Goal has three points, and it has no `Added after Discussion` entries:
- **G1:** creel carries a tented sender's mail to an orch of its own hub.
- **G2:** a tented sender's mail to any other untented strand of the hub stays refused.
- **G3:** a tented sender's mail to an untented receiver of another hub or machine stays refused.

**Per change:**
- **C1** (`internal/creelengine/tenting.go:164-172`, new `refuseTentedMail`; `tenting.go:182` and `forward.go:16` call it): builds G1. It builds G2 by passing every receiver that is not an orch to the unchanged `refuseTentedReceiver`. It leaves G3 alone: `Deliver` in `receive.go` and `DeliverMachine` in `machineinbound.go` still use `judgeReceiver`.
- **C2** (four new rows in `TestStore_TentedSenderMail`, `internal/creelengine/tenting_test.go:162-165`): forced by C1.
- **C3** (comments in `doc.go:95-96`, `tenting.go:2,176-177` and `forward.go:11`; `docs/overview.md:836`; `pattern/PATTERN-agent-addressing.md:30-31`; `pattern/PATTERN-tent-exits.md:38`; the new clauses in the two `PATTERN.md` entries): forced by C1, since without them these texts state the old rule.
- **C4** (commit 55ed85484, which rewords other parts of the two `PATTERN.md` entries, such as "with the sender confirmed" to "sender-confirmed" and "credentials" to "tokens"): forced by C3. The commit message says the added clause pushed the entries past the rule-text cap. Whether the shortened wording keeps each rule's meaning belongs to the affected-set lens and the handler.

**Per decision:**
- **G1:** C1, with C2, C3 and C4 forced by it. It covers post, reply and forward, but not inject (F1 below).
- **G2:** C1, held by the existing refusal rows.
- **G3:** no change needed. The receive paths are untouched and still refuse.

**Findings:**

**F1**
- Severity: MEDIUM
- Class: decision
- Location: `internal/creelengine/tenting.go:164-172` and `internal/creelengine/verbs.go:1058-1062`
- Summary: G1 asks creel to carry a tented sender's mail to its hub's orch, but the diff exempts only post, reply and forward. An inject into the orch stays refused.
- Evidence:
  - The board entry's "What was seen" names "a post, reply, inject or forward" as the mail that is refused, and the pre-change `doc.go:93-94` says the same. In the repository's own wording, an inject is a kind of mail.
  - The "Idea" asks to carry "a tented sender's mail" to the orch, with no exception for inject.
  - The narrowing appears only in the writer's own claim, `_lym/landing/summary.md`, under "Design decisions", which states the exception covers mail only. The record's Rulings section is empty and holds no ruling on it.
  - `inject` still calls `refuseTentedReceiver` at `verbs.go:1060`, and the new row `GuardsTheGoal_ATentedOrchsInjectIntoItsHubsUntentedOrchIsRefused` (`tenting_test.go:165`) pins that refusal.
  - Narrowing may be the safer reading, because an inject types the sender's text straight into an unconfined session's turn. That makes this a scope call for the parent, not something a fixer settles.
- Fix: leave the code in place and defer the finding to the run's parent. The parent rules whether inject belongs to the exception the Goal asks for, or files a board note.

No other change lacks a trace, and no other goal point lacks a change.

I made no tool calls and created no throwaway repository.
