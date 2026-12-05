```yaml
lens: code-scope
outcome: reported
```

Task: map each change in the diff to the board-entry goal point it builds (code-scope lens).

**Decisions (goal points of `## Goal`; the record has no `Added after Discussion` entries):**
- G1 — a research entry of this kind states who runs the trial programs and from where.
- G2 — a research entry says which standing rules it lifts (scratch location, shell-started processes, `TMUX` in the environment).

**Per change:**
- C1 — `internal/heddleengine/board-policy.md` research bullet (diff 003 lines 9–14). It builds G1: who runs each program and from which directory, either the writer from its pane or the operator from a host shell. It also builds G2: the body names each lifted rule, the examples given are scratch location and shell-started processes, and `TMUX` removal is stated.
- C2 — `contracts/stencils/darn/darn-fragment-report.md` added passage (diff 001 lines 10–22). It traces to G1 and G2 on the reader side. The goal's problem is that "nothing in the research entry says which wins". A body that states runner and lifted rules settles that only if the writer is told to follow the body over its standing rules. The ask-parent and no-parent branches settle the case the body leaves open. The operator-runner branch carries out G1's "who runs" when the runner is the operator, whom the writer otherwise lacks ("No operator is present", `darn-template-write.md` line 22).
- C3 — `internal/darnengine/doc.go` lines 9–10 (diff 002). This edit is forced by C2. The package doc describes the report passage that `DarnTable` composes (doc.go lines 31–32), and C2 changes that passage.

**Per decision:**
- G1 — built by C1 and C2.
- G2 — built by C1 and C2.

**Findings:** none. Every change traces to G1 or G2, or is forced by one that does. Every goal point is built. The range's one commit (35f3a13ea) carries no `Pattern-Departure:` trailer, and none is needed.

Throwaway repositories created: none.
Tool calls: none.
