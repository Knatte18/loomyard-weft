```yaml
lens: leanness
outcome: reported
```

Lens: leanness. I looked for content in the decision record that should move to the support log or be cut.

Findings:

1. LOW — `## Auto-mode assumptions`. The section repeats D1, D5 and D4 word for word in short form, and the support log's Question ledger already marks each of those as an auto-pick. Fix: cut each bullet down to a pointer such as "D1, D4, D5 are auto-picks; see the support log". The section is required, so it cannot be dropped, but it should not restate the decisions.

2. LOW — D1's Rationale, "the way creel's `Delivery` seam is filled there", and the D1 paragraph on creelengine imports. That paragraph says the same thing as the Constraints bullet on `PATTERN-reed-panes`. Fix: keep the import rule in D1 and shorten the Constraints bullet to a pointer to D1, or the other way round. Right now it is stated twice.

3. LOW — the Constraints bullets for `PATTERN-closed-area`, `PATTERN-child-processes` and `PATTERN-agent-addressing`. Each one repeats something D1, D5 or D2 already says, for example D5 already names `selfexec.LymBinary`, logger and `runproc.ChildRecord`. Fix: drop these restatements, or reduce them to the entry name alone. Keep the `PATTERN-daemon-wakeups` keep-warm bullet, because D5 states it only in passing.

4. LOW — D3's last paragraph, "Creel's own delivery stays the one way text reaches another session's pane". The Scope "Out" list says the same thing. Fix: keep only one of the two.

5. LOW — D5's Rationale, "a run outlives a creel daemon restart…". This is real design content that the plan writer needs, so keep it. The fuller deliberation (holding the run loop in the daemon) is already in Rejected alternatives. Nothing to move.

6. LOW — `## Notes for the plan writer`. The first bullet, about await-forks needing only guid resolution, is a fact a decision depends on, because D3 says `list` answers it. It could move into D3, but it is acceptable as a hint. The second bullet is fine.

7. MEDIUM, a cut candidate — the Scope "In" list enumerates the verbs: shuttle run, agent, open, await, await-forks, state, loom, burler, webster, gate fixer, creel liveness and the orch verbs. This is the kind of call-site enumeration the plan computes, and it goes stale. It also conflicts with D6's general rule. Fix: replace it with "every reed call a lym verb makes from inside a tent (D6)", and if needed keep the entry's own named examples. The operator-only verb list in parentheses has the same problem, though D6 needs some definition of "operator-only". Keep it as a class ("reed verbs that place, attach or arrange windows and clients") rather than as a list.

8. LOW — the Goal paragraph's last sentence ("Outside a tent… as today") repeats D8. It is acceptable in the Goal, but one of the two could go.

The support log fits its contract and I found nothing to relocate from it into the record.

Tool calls: none.
