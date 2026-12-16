```yaml
lens: leanness
outcome: reported
```

Task: a leanness review of the decision record and support log, looking for content to move or cut.

1. **MEDIUM — Open risks, the third bullet** ("The entry names the orchs on both machines; a machine that only serves runs no orch…").
   - D12's rationale already settles this, and the third Auto-mode assumption says it again. A point the writer settled is not a question for the parent, and Open risks is where Discussion-Review raises questions to the parent.
   - The fix is to cut the bullet. It carries no requirement that D12 lacks.

2. **LOW — Open risks, the second bullet** (a package added after approval needs the next root step).
   - It restates D9's Bound almost word for word.
   - If the departure from the entry's "at most once per machine" is meant for the parent, keep the bullet but reduce it to that question, and point to D9 instead of repeating its mechanism.

3. **LOW — Auto-mode assumptions.**
   - Every bullet repeats a choice that a decision already states: the namespace container is D6, the serve-only machine is D12, the logon task is D10, the pool as a sum of caps is D14, and packages approved with the hub is D9.
   - The section is required, so keep it, but make each line a one-clause pointer (for example "D6: the entry's container read as a namespace container"). That way the choice lives in one place.

4. **LOW — Notes for the plan writer, the last bullet** ("The sshd experiment's steps are in the support log's interview").
   - The plan writer never reads the support log, so the pointer leads nowhere.
   - Cut it. D6's rationale already carries the observed results.

5. **LOW — D6 Rationale.**
   - It narrates the experiment step by step, and the support log's Turn 3 repeats the same sequence.
   - The completeness-before-leanness test says to keep the observed failure for each requirement, because the record must pin the tool fact.
   - The fix is to compress it to a single sentence pinning the observed results, naming OpenSSH 10.2p1 and the four refusals, and leave the order of the attempts to the support log.

6. **LOW — Constraints.**
   - Several bullets only restate PATTERN entries that bind every change anyway: PATTERN-child-processes, PATTERN-daemon-wakeups, PATTERN-refusal-way-forward and PATTERN-file-length.
   - The PATTERN-file-length bullet also duplicates D7 and the `PATTERN-file-length` change bullet.
   - The last bullet ("The operator approves; no strand, tent or message approves…") repeats the bounds of D11, D13 and D15.
   - Keep only the constraints that say how this design meets an entry: the PATTERN-gate-farm, PATTERN-lym-release, PATTERN-cli-cobra and PATTERN-config-layers bullets.

7. **LOW — D16 Rationale, its last sentence** (the farm user's server is the other task's work).
   - It duplicates the second bullet of Scope's Out list.
   - Keep it in one place, Scope.

8. **LOW (consistency, outside my lens) — support log, Q11.**
   - It reads "listed in Open risks' neighbour D17 and rejected alternatives", which is garbled.
   - The rendezvous server is in D17 and in the rejected alternatives, not in Open risks.

I made no further tool calls.
