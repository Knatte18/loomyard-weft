```yaml
lens: leanness
outcome: reported
```

Task: review the decision record and support log through the leanness lens, looking for content to move or cut.

**Findings**

1. MEDIUM — `## Notes for the plan writer`, first bullet: it duplicates `relevant.md`, so cut it.
   - It names `internal/dobbyengine/piecer.go`, `internal/boardengine/intakeguard.go` and `internal/boardcli/cli.go` as models. `relevant.md` already lists all three with the same reasons.
   - The spec says the list of code the writer read "belongs here [relevant.md], never in the decision record."
   - The first two names also repeat D5's Rationale ("the intake guard already judges…") and D1's (the piecer).

2. MEDIUM — `## Open risks`: the one risk restates D5's bound, so it is not an open risk. Cut it, and leave the section with "None."
   - D5's Bound already says "A note the orch took first is gone or a task when the agent's write lands, so that write is refused, never doubled." The risk repeats this almost word for word.
   - Open risks is for questions only the parent can settle, such as an outdated entry, a conflict with another run or a contradicting commit. This race is settled by the record's own design.

3. LOW — `## Notes for the plan writer`, second bullet: it repeats D3, so cut it.
   - D3 already says "`darn-from-triage` keeps `orch` at `full`: … the line's ask keeps reading from that row."
   - With bullet 1 gone too, the section can go. It is optional.

4. LOW — D2 Rationale, last sentence ("One key, not one per note type, since a line mixes types."): this is a rejected alternative, so cut it here.
   - The support log's Rejected alternatives already carries it: "One model key per note type: a line mixes bug, enhancement and feature notes…"
   - The compaction rule says `## Decisions` carries Decision + Rationale only, with no rejected alternatives.

5. LOW — `## Auto-mode assumptions`: two bullets restate decisions word for word. Keep only the picks that add a reading the decisions don't state, which are the `depends_on` reading and the bundled-fixes placement.
   - "The default model is `sonnet`, one key for every note type" repeats D2.
   - "A task in a live project … stays draft for the orch; the agent never releases a project" repeats D4 and D5.

6. LOW — `## Constraints`: several bullets restate repo-wide PATTERN rules that bind every plan anyway, so trim them.
   - These are `PATTERN-reed-panes`/`shuttle-provider-seam`, `PATTERN-tolerant-records`, `PATTERN-stencil-ownership`, `PATTERN-hub-events` and `PATTERN-config-key-names`.
   - Each restates the generic rule without adding anything specific to this task.
   - The completeness test fails only for bullets that carry a task-specific requirement. Keep those:
     - triage record and report under `.lym` via the dobby geometry;
     - triage agent code in its own file;
     - `checkDiscussedPromotion` still applies;
     - "a failed event write never fails the triage step".

7. LOW — `## Scope`, In list: the package-by-package list largely restates the Decisions. That is acceptable as a scope boundary. Only the Out list carries information that appears nowhere else, so keep it.

**Other things I noticed** (not leanness):
- D6's wake-line prefix `[dobby triage agent]` contains spaces, unlike `[dobby piecer]`. A parser keyed on the prefix may want `[dobby triage-agent]`.
- Support-log Turn 1 is appropriately distilled. Nothing to move.

Further tool calls: none. My context held both files, the rubric and the spec.
