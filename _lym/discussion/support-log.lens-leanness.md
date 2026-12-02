```yaml
lens: leanness
outcome: reported
```

Lens: leanness. I looked for content in the decision record and support log to move or cut, and noted other issues as I went.

1. **MEDIUM** — PATTERN changes, `PATTERN-config-layers`. This "changes" bullet repeats the current overview line word for word, so as a change it does nothing. The real change, to the background's per-task key list and its account passages, appears only in Notes for the plan writer. Those notes are optional hints and never a requirement.
   Evidence: the bullet's text matches the entry line in the prompt's PATTERN index exactly. The first Notes bullet carries the actual change.
   Fix: move the background change into D11 (task_account in the per-task key list) and D1 (letters), so it binds the plan writer. Then cut the Notes bullet. Either keep the PATTERN bullet as the declaration of the background edit, or drop it if only overview-line changes belong there.

2. **MEDIUM** — Glossary line, now in Acceptance criteria. The prompt says that when the design settles what a lym term means, the writer records it as a decision that gives the glossary line. Here the new **account** line appears only inside a `Review:` criterion, not in a Decision.
   Evidence: the last Acceptance bullet holds the full line, and no D-entry states the new term.
   Fix: give the line in D3, or in a short D-entry of its own, and keep the `Review:` bullet as a pointer to it.

3. **LOW** — Goal. The Goal restates the mechanisms of D8, D9, D10, D11 and D12 ("about 85%", "picked per fresh session from a forecast", "dobby starts a new run only while…").
   Fix: cut the Goal to the outcome and leave the mechanisms and the 85% figure to the Decisions, so each is said once.

4. **LOW** — Scope "In". This list is the D1–D15 titles in other words.
   Fix: shorten it to the boundary lines that are not obvious from the Decisions. Keep Out as it is, since it carries real exclusions.

5. **LOW** — Auto-mode assumptions. Each bullet repeats a choice already stated in a Decision: 85% as a constant in D8, the positional map in D3, idle sessions in D7, register creating the directory in D2. "Pacing always on" is not stated in any Decision.
   Fix: reduce each to a pointer such as "target constant (D8)". Move "pacing always on, with run caps as the manual hold" into D10, where it is a requirement.

6. **LOW** — D1 rationale, last sentence. "Number n to the n-th letter matches D3's default map…" restates D3's rationale.
   Fix: cut it from D1.

7. **LOW** — D7 rationale, second sentence. "The design rests on no field … beyond rate_limits" repeats the last Constraints bullet.
   Fix: keep it in one place.

8. **LOW** — D8 rationale. The 2026-12-01 anecdote is history and carries no requirement, since the measured case already lives in Acceptance.
   Fix: move it to the support log.

9. **LOW** — D12, first sentence. It describes behaviour that already exists and stays ("already resolves …; that stays").
   Fix: cut it to the new part: compare at beam-up and relaunch on a difference, and resolve before `lym beam create`'s first launch.

10. **LOW** — Constraints, PATTERN-fabric-boundary. "Nothing here reaches fabric" constrains nothing.
    Fix: cut the bullet. The PATTERN-reed-panes bullet duplicates D4's own last sentence; keep one of the two.

11. **LOW** — Notes for the plan writer, third bullet. "accountpick.go … give way … rather than living beside them" repeats D9's "the pick by expiring quota and the threshold check are removed".
    Fix: cut the bullet.

12. **LOW** — Acceptance criteria. The list has about 19 test bullets, one or more per Decision. Some could be one broad test: the two D1 tier0 bullets (resolution and legacy value reading), D6 with D7 (both status-line-call recording), and the two D8 bullets.
    Fix: merge these to match the rubric's few-broad-tests rule. This is emphasis only; each bullet is already a fairly broad scenario.

13. **LOW** — Open risks, third bullet. That reservations do not cross machines is a known bound of D10's design, not a question for the parent.
    Fix: state it as part of D10's Bound and drop it from the risks.

Tool calls made: none.
