```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens. I traced each change in the diff to the goal points of the board entry.

**Decisions (the goal points under `## Goal`; the record has no `Added after Discussion` entries)**
- G1: the notice names the member run going.
- G2: the notice names the released tasks that wait on it.
- G3: the notice keeps the way-forward tail of the Idea's example, `no other released task can start; way forward: propose the next task to the operator`.

**Per change**
- C1, `internal/dobbyengine/starts.go:283-303`: `projectRunGoing` is rewritten over the new per-slug `runGoing`. This is forced by C2, which needs the run-going test for one slug. The doc comment moved with it, and the lane ordering behaves the same.
- C2, `internal/dobbyengine/starts.go:348-376`: the new `dryLaneLine`. It traces to G1 through the `going` clause, to G2 through the `waits on` clauses, and to G3 through the `no other released task can start` and `way forward` tail.
- C3, `internal/dobbyengine/starts.go:329`: `noticeDryLanes` posts `dryLaneLine` in place of the old fixed line. It traces to G1, G2 and G3.
- C4, `internal/dobbyengine/doc.go:115-117` and `docs/overview.md:914`: these restate the notice's new content. Both are forced by C2 and C3, which made the old text stale.
- C5, `internal/dobbyengine/starts_test.go:1034-1076`: the expected strings and the waiter case are new. They are forced by C2 and C3, because the old pinned line would fail.

**Per decision**
- G1 is built by C2 and C3.
- G2 is built by C2 and C3. The diff lists every pending dependency of each released waiting task, not only the run going. It also lists waiters held by entries outside the lane. The Idea gives its line as an example ("such as"), so a fuller listing still builds G2 and adds no unrequested behaviour.
- G3 is built by C2 and C3. The tail matches the example word for word, and the old `propose its next task` becomes `propose the next task` as the example writes it.

**Findings**

None. Every change traces to a goal point or is forced by one that does, and every goal point is built.

**Tool calls:** none.
