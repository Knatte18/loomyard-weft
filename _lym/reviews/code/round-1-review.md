---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: consistency
    origin: lens:code-affected-set
    location: internal/dobbyengine/reinterpret.go#retiredFlag
    summary: The renamed-value reinterpretations still flag a value in a worktree's own beam.yaml with a manual way forward and still document that only the hub file is rewritten, while reconcileWorktree now rewrites that same file in the same walk, so the orch gets two contradicting notices.
    fix: "In internal/dobbyengine/reinterpret.go, make retiredFlag return, for a value in a worktree's own file (local false) whose key and retired value appear in one of renamedValues(), the line \"<path> sets <key name>: <retired>, which is retired; the reconcile walk of <label> rewrites it to <replacement> and commits the file\" instead of the manual way forward; keep the local-file line and the required/land_notice lines of ReinterpretPerTaskSettings as they are. Rewrite the doc comments of ReinterpretPullRequestModes (reinterpret.go:76-77) and ReinterpretAutonomyFull (reinterpret.go:104-105) to say a renamed value in a worktree's own file is rewritten by the walk of that worktree and only a local-file value needs the way forward. Update the expected flag rows that assert the {worktree} wording in internal/dobbyengine/reinterpret_test.go at lines 293, 303, 331, 428 and 727 to the new line; unverified that no other test asserts the old {worktree} text beyond that grep of internal/dobbyengine and internal/hubreconcile."
  - id: F2
    severity: MEDIUM
    class: design
    origin: lens:code-tests
    location: internal/dobbyengine/hubdefaults_test.go:222
    summary: No test fails if Reported stops keeping a waiting setting the prime already sets out of the notice, a behaviour the diff adds and the change description states as a design decision.
    fix: "In TestMoveHubDefaultsToPrime (internal/dobbyengine/hubdefaults_test.go), add a field such as `wantNoLine string` to the table, set it to \"beam.pull_request\" on the row \"with an upstream, a key the prime sets stays in the hub file until the upstream sets it\", and after building `lines` assert with t.Errorf that no line contains it; the row's settings hold only that key, so the reported lines must be empty there."
  - id: F3
    severity: MEDIUM
    class: consistency
    origin: handler
    location: internal/dobbyengine/config.go#LoadConfig
    summary: "The board entry asks to fix two bugs (a value in the hub's default beam.yaml failing a load, and a renamed value left in every worktree's own beam.yaml), and no commit of the range carries a Root-Cause: trailer."
    fix: "Give the fix commit of this round a `Root-Cause:` trailer naming the defects the diff removes: LoadConfig checked a per-task value whose winning layer was the hub's default beam.yaml, which no task reads; and a renamed per-task value was rewritten only behind once-per-hub and once-per-machine markers, which never covered a worktree's own tracked beam.yaml."
  - id: F4
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/hubreconcile/beamdefaults.go:125
    summary: While a moved key waits for the prime's upstream, the stamp stays stale and every verb re-walks, so the refused-value lines of moveLines are mailed to the orch again on every walk instead of once per build.
    fix: "In moveBeamDefaultsToPrime's final return (internal/hubreconcile/beamdefaults.go:125), when `waiting` is non-empty, pass moveLines only the settings whose Refused is false; the walk on which nothing waits then reports the refused lines once. Leave the early return at beamdefaults.go:42, which no waiting setting reaches, as it is."
---

### [MEDIUM] Reinterpretation flags contradict the new worktree-file rename

**Location:** `internal/dobbyengine/reinterpret.go#retiredFlag`, with the doc comments at `reinterpret.go:76-77` and `:104-105`.

**Issue:** `reconcileHubWide` applies the registered reinterpretations at `walk.go:277`, and `flagRetiredValues` flags each renamed value it finds in a worktree's own file with "way forward: run `lym config beam --set …`". The same walk then runs `RenameWorktreeValues` in `reconcileWorktree` (`walk.go:406`), rewrites that file and mails "is retired; it now reads …". The doc comments still say "since only the hub file is rewritten". The marker gates this for the current renames, but the entry's stated goal is the migration for the next renamed value, and that run will mail both lines.

### [MEDIUM] The no-repeat rule for a waiting setting has no test

**Location:** `internal/dobbyengine/hubdefaults_test.go:222`

**Issue:** `Reported` keeps a waiting setting the prime already sets out of the notice. The row that builds that state has no `wantLines`, the loop checks only for wanted text, and the integration test's second walk never reads the mail. A `Reported` that always returns true passes every test.

### [MEDIUM] No Root-Cause trailer for the two bug fixes

**Location:** `internal/dobbyengine/config.go#LoadConfig`

**Issue:** The amended entry asks to fix two bugs: the failed load in its first section and issue #317 in its second. `git log` over the range shows five commits, and none carries a `Root-Cause:` trailer.

### [LOW] Refused-value lines are mailed on every walk while a key waits

**Location:** `internal/hubreconcile/beamdefaults.go:125`

**Issue:** A waiting key sets `deferred`, so `walkHub` leaves the stamp stale (`walk.go:160`) and each verb that loads a reconciled config walks again. Every such walk returns `moveLines`, which includes each refused setting's line, and `reconcileHubWide` mails them through `notifyReinterpretations` (`walk.go:313`). Before the diff a refused value alone never kept the stamp stale, so its line went out once per build.

## Rejected

- No test covers the rename step's failure path in `reconcileWorktree` (lens:code-tests, LOW). The path is the shared `failRestoringConfig` restore, which only a `configengine.Set` failure reaches. No real input provokes it without a stand-in for the module's own config writes, which PATTERN-test-stand-ins forbids.
- No test covers `RecordsFileAtUpstream`'s read-failure path (lens:code-tests, LOW). It propagates a `gitrepo` error with the file named and adds no logic of its own. A failing ref or blob read cannot be produced in a hermetic fixture without a stand-in for the repository's own git client.
- A configured upstream whose tracking ref is missing counts as no upstream (lens:code-correctness, LOW). That state means the checkout knows of no remote branch, so no machine reads the prime through that upstream. This is the existing, documented contract of `upstreamSHAAt`, and the diff does not change it.
- A blast radius of `reconcile` names too little, since `LoadConfig` changed (handler). The `LoadConfig` change only removes a refusal for a value no task reads, so it breaks no load. Every other change runs inside the reconcile walk.
- Holding a key the prime already sets until the upstream sets it goes beyond the entry's Idea (handler and lens:code-scope). The entry's lead sentence asks to drop "a key only once the prime's upstream holds it", and dropping a prime-set key earlier reopens the same race. The change keeps within the entry.

## Focus departures

None. Every focus entry was driven. The default-file load skip and the notice naming the prime's file hold. The rename covers the prime, a missing file and an already-migrated file. The upstream gate holds with no upstream, a missing file at the ref, a failed read (the walk fails) and a later walk that finishes the drop. The new tests use independent literals. The two tests repaired in 6ea75f966 are new in this range, and neither had an assertion loosened. The PATTERN and doc.go text names none of the tooling that wrote the change.
