```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens. I traced each change in the diff to the board entry's goal points and checked for unrequested scope.

**Decisions** (the record is a decision record alone with no `Added after Discussion` entries, so the goal points of the board entry under `## Goal` in `_lym/discussion/decision-record.md` are the decisions):
- G1: the Darn/Write stage flags an entry whose change to the gate's own code cannot be measured after the change within its run (record line 11).
- G2: such an entry plans the after measurement as a step after landing, once the new `lym` is installed (record line 11).
- G3: suggested fix: guidance or a check in the entry-writing stage, so that an entry measuring the gate's own cost splits the after measurement into a post-landing step (record line 13).

**Per change:**
- C1, `internal/heddleengine/board-policy.md:65-69` (new Tasks bullet): traces to G3 (guidance where entries are written) and G2 (the after measurement becomes a note that depends on the entry and runs once the landed `lym` is installed).
- C2, `contracts/stencils/darn/darn-fragment-make-change.md:27-32` (writer's measurement rule): traces to G1 ("say so in your post to your parent") and G2 ("file the after measurement as a note that depends on this task, to run once the landed `lym` is installed"). The clause "name that note in the change description's design decisions" is part of the same flag, the record's way of reporting it. It follows the existing rule at lines 48-49, so it is not new scope.
- C3, `contracts/stencils/darn/darn-fragment-make-change-gated.md:54-59`: same text as C2 in the gated variant, tracing to G1 and G2. The writer's Step 4 has two fragments, so G1 forces this second copy: a gated run would otherwise go unflagged.

**Per decision:**
- G1 is built by C2 and C3.
- G2 is built by C1, C2 and C3.
- G3 is built by C1, and by C2 and C3 as the Darn/Write half of "the entry-writing stage".

**Findings:** none.

I considered and dismissed the generalization in C1: it says "a `lym` verb its own change alters" where the entry says "the gate's own cost". The reason the entry gives (the installed `lym` runs old code, and a branch build would become the config writer) holds for any `lym` verb. The bullet still names `lym gate test` as its example, and it adds no behavior beyond the split the entry asks for. In C2 and C3 the rule stays inside the existing clause for "an entry whose deliverable is itself gate measurements", so it is no wider there. This is not unrequested scope.

Tool calls: none. Created no throwaway repository.
