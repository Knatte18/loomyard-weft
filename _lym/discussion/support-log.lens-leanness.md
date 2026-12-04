```yaml
lens: leanness
outcome: reported
```

Task: a leanness review of decision-record.md and support-log.md, looking for content to move or cut.

**Findings**

1. **MEDIUM — `## Open risks`: neither bullet is a risk, and both repeat other sections.**
   - Bullet 1, that a hub below `full` must set the cadence to `off`, is the consequence of the third Auto-mode assumption, which states the same thing.
   - Bullet 2, the older build refusing `off` and `halts`, repeats the third Constraints bullet nearly word for word.
   - The prompt reserves Open risks for questions only the parent can settle, and neither is one.
   - Fix: cut both bullets. The "change description says so" requirement is the one point that would be lost, so move it into a `Review:` acceptance bullet or into D6.

2. **LOW — `## Auto-mode assumptions` repeats Decisions and Scope.**
   - "Batch defaults are 60 minutes and 10 notes" repeats D6's template values.
   - "The orch's board writes are not refused by level in Go" repeats Scope's Out list.
   - "The middle level is named `halts`" repeats D1.
   - Fix: keep only what the assumption adds, which is that each pick was made without the operator. List the picks by their D-ids instead of restating their values.

3. **LOW — `## Goal` restates the board entry.** The numbered list of the operator's four points copies the entry body, which the plan writer can read on the board. The one-sentence goal above the list already carries the aim. Fix: cut the list, or shorten it to one line that points to the entry.

4. **LOW — `## Scope` Out list carries rationale.** The first bullet's "lym cannot tell an orch write made on the operator's word…" is deliberation, and it already sits in the support log's Rejected alternatives. Fix: keep the exclusion and drop the reason clause. The parenthetical pointer to the support log is useless to the plan writer, who never reads that log.

5. **LOW — D4 lists call sites.** The "That covers at least…" sentence is a call-site list, which is Plan's job. The decision itself is the first sentence, that each branch asks the table. Fix: move the list to `## Notes for the plan writer` as a head start. Nothing is lost, because "at least" already makes it non-binding.

6. **LOW — `## Notes for the plan writer`, second bullet, repeats relevant.md.** `internal/dobbyengine/triage.go` is already in relevant.md with the same reason. Only the clause about the prime's intake-seam wiring is new. Fix: keep that clause and drop the rest.

7. **LOW — D1 rationale is deliberation.** "the operator's own proposal" belongs in the support log, and Q1 already records it there. The first clause of the rationale is enough.

Nothing in D3's table, D6 to D9 or D10 fails the completeness-before-leanness test. Each carries requirements the plan writer needs, so none should move.

Further tool calls: none.
