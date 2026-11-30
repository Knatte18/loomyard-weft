```yaml
lens: code-correctness
outcome: reported
```

The diff's new rules hold for every case I ran except two, which give MEDIUM and LOW findings, plus a NIT. I reviewed with the code-correctness lens: I walked each rule the diff adds or changes in `burler-review-format.md` and `burler-step-fix.md` against the code and settings that act on it.

**Each rule, the case I ran, and the result**
1. `burler-review-format.md:45`, a `fix` that moves, widens or drops an assertion names "still fails when the code is broken" as unverified. Case: a fix drops a test's only assertion. The fixer's unverified-fact rule (`burler-step-fix.md:30-31`) makes it check before applying, and the red-check rule gives it the way to check. **Correct.**
2. `burler-review-format.md:46-49`, a record the parent must make goes in as a `decision`-class finding.
   - Case A, a segment with `NotifyParent` set and no escalation (`burlerfix.go` `sendDecisionFindings`): the parent gets a line telling it to run `lym loom decision add`. **Correct.**
   - Case B, standalone burler with no notifier (`fix.go:141`): the finding becomes fixer work, and the fixer defers the record part under `burler-step-fix.md:54`. **Consistent.**
   - Case C, Code-Review (`jacquard-recipe.yaml:405-412`, which sets `escalate_decisions: true` and `scope_closed: true`), with a `No test seam` request: the Bouncer escalates, and `answerRoute` (`bouncerdecision.go:327-339`) tells the parent that `lym loom decision add` refuses. It says to file the call as a board note, or to rule it in scope, which hands it to the next fixer, who must defer it again. **Wrong: see F1.**
3. `burler-review-format.md:50`, a split finding (a record finding plus a separate change finding). Case: in Code-Review the parent accepts the decision finding, and the fixer fixes the change finding. `settleDecisionAccept` rules only on decision findings and keeps open BLOCKING entries of other classes. **Correct.**
4. `burler-step-fix.md:54-55`, a `fix` key that asks for a message has that part deferred and the rest made. Case: a BLOCKING finding whose code change is made while its message part is deferred. The fixer report allows one disposition per finding. If the fixer picks `deferred`, `escalationfacts.go:146-153` lists the finding as a deferred BLOCKING, which is the same outcome as the incident Part 1 reports. **Wrong: see F2.**
5. `burler-step-fix.md:57-70`, red-check.
   - Step 2 matches the real CLI form (`lym gate test --tier N &lt;targets&gt; -- &lt;args&gt;`). A filter that matches no test shows as "not ran", and the rule catches it with "shows the test ran and failed". A compile error is not told apart from a failure: breaking the code by deleting a line can stop the package compiling, which also reads as "failed". This is a minor gap, not a finding.
   - Step 3 fits before the source fix scope's per-finding commit, which happens "once green".
   - Case: an overlay fix scope. The red-check step runs `git diff`, but the overlay rules say "you run no git commands at all". Overlay rows (plan, discussion, proposal) hold no tests, so this is unreachable in practice. **See F3.**
   - No-gate fallback: the not-red-checked test is named in the list of changes. `burler-template-fixer.md:49` names the same refusal in the deferred section. The two sections agree, so this is no finding.

**Findings**

- **F1 — MEDIUM, design**
  - Location: `internal/shedadapters/bouncerdecision.go:327` (`answerRoute`, the closed-scope branch).
  - Summary: in Code-Review, the escalation brief for a `decision` finding that asks for a `No test seam` or `No bug fixed` entry tells the parent that `lym loom decision add` refuses. It sends the parent to a board note, or to an in-scope ruling the fixer cannot carry out. In fact those two bug entries are still taken. So the new routing reaches the parent with a wrong way forward, and the change description's routing claim holds only in part.
  - Evidence: `internal/loomcli/decision.go:2161-2162` (only a bug's "No test seam" or "No bug fixed" entry is taken); `contracts/recipes/jacquard-recipe.yaml:409-412`; `bouncerdecision.go:335-338`.
  - Fix: in the closed-scope branch of `answerRoute`, add a sentence that a finding asking for a bug's `No test seam` or `No bug fixed` entry is still recorded with `lym loom decision add &lt;slug&gt; --by parent`, and keep the board-note route for every other call.
- **F2 — LOW, design**
  - Location: `contracts/stencils/burler/burler-step-fix.md:54`.
  - Summary: the partial-deferral rule names no disposition for a finding whose change was made but whose message part was not. `deferred` makes `escalationfacts.go:146-153` escalate a BLOCKING whose code change landed, which repeats Part 1's symptom.
  - Evidence: `internal/shedadapters/escalationfacts.go:146-153`; `burler-step-fix.md:108-112`.
  - Fix: name the disposition, for example `fixed-differently` with a `reason` that names the part not sent and why. Keep `deferred` for a finding none of whose change was made.
- **F3 — NIT, consistency**
  - Location: `contracts/stencils/burler/burler-step-fix.md:65`.
  - Summary: red-check step 3 orders `git diff`, while an overlay fix scope (`prompt.go:375-380`) forbids any git command. A literal conflict, which overlay targets, holding no tests, are unlikely to reach.
  - Evidence: `internal/burlerengine/prompt.go:376-380`; `contracts/recipes/jacquard-recipe.yaml:280`.
  - Fix: make step 3 "Restore the code and check that only your intended changes remain (with `git diff` where your fix-scope rules let you run git)".

**Tool calls**
1. `escalationfacts.go:130-160` and a grep for `fix_scope` in the recipes: to see how a `deferred` disposition is acted on and which rows use overlay, which my context lacked.
2. A grep for `overlay` in the recipes and `entries_burler.go`: to confirm which rows run the overlay scope, since the first grep's pattern missed `fix-scope:`.
