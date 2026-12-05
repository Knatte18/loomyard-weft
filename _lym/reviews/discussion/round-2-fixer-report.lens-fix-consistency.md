```yaml
lens: fix-consistency
outcome: reported
```

Task: check, through the fix-consistency lens, that the decision-record changes agree with their sibling decisions, criteria and cross-references.

Findings:

1. LOW — D1 Bound, unchanged text next to the changed D4 release bullets ("it releases a draft task the agent left in a live project through that project, as it does any draft task, and passes over a released one").
   Summary: the fix left this twin of D4's draft rule stale. D4 now leaves draft every task that waits on something, no-project and done-project tasks included, and has the orch's Releasing notes pass set `depends_on` before releasing. D1's Bound still describes the agent's drafts as live-project tasks only, released "through that project".
   Evidence: D4 now says "leave every other task draft with status `""`, a task in a live project included, … for the orch's Releasing notes pass to set its `depends_on` and release it". D1 Bound says only "a draft task the agent left in a live project".

2. LOW — D4's escalation sentence, unchanged next to the new "set no `depends_on`" bullet ("when a note needs a Discussion, a project or the view across runs beyond `depends_on`").
   Summary: "beyond `depends_on`" assumed the agent read the view across runs to set `depends_on`. Now the agent only runs the release test and leaves draft a task that waits on something, so the phrase points at a call the agent no longer makes. It should say "beyond the release test" or similar.
   Evidence: the new D4 bullets "set no `depends_on`: the orch's Releasing notes pass sets it…" and "test each task for release by the `depends_on` rule…".

The rest of the change set agrees across the record:
- The Goal, the D3 row, D4, D5's release clause, refused list and Bound, and the D8 glossary all name the waits-on-nothing release.
- The D1 and D6 seen/held twins match, and the new acceptance rows match D5.
- D6's level source agrees with D1's start condition and in-flight state.

The parent path-(c) entry still conflicts with all of this, but that is F12 and outside this lens.

Tool calls: none. My context held the changed file and the cited code.
Throwaway repositories created: none.
