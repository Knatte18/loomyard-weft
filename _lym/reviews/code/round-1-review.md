---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: decision
    origin: "lens:code-correctness"
    location: internal/shedadapters/bouncerdecision.go#answerRoute
    summary: In Code-Review a decision-class finding asking for a No test seam or No bug fixed record reaches the parent through a brief that says lym loom decision add refuses and sends the call to a board note, though decision add still takes exactly those two bug entries
    fix: "The record's added entry limits this task to stencil wording with no Go change, and the brief's text is Go-filled, so the parent chooses. Choice one, accept the gap: the parent's own instructions already name the bug-entry exception, and the routing claim in _lym/landing/summary.md (\"Decision-class findings already go to the parent ... so the request reaches the one session that can act on it\") is narrowed to say that in a closed-scope segment the Bouncer's brief does not name the exception. Choice two, build it: in the closed-scope branch of answerRoute (internal/shedadapters/bouncerdecision.go:327), add a sentence that a finding asking for a bug entry's No test seam or No bug fixed record that changes nothing else is still recorded with `lym loom decision add <slug> --by parent`, keep the board-note route for every other call, correct the scope_closed comment at contracts/recipes/jacquard-recipe.yaml:409-411 the same way, and add the test row the change needs."
  - id: F2
    severity: MEDIUM
    class: consistency
    origin: "lens:code-affected-set"
    location: contracts/stencils/burler/burler-review-format.md:46
    summary: The amended entry reports two defects to fix, yet commit 5fc66041e, the range's only commit, carries no Root-Cause trailer
    fix: "Give the fixer's commit for this round a `Root-Cause:` trailer naming the two defects the range removes: the review format let a reviewer's fix key prescribe a message the fixer seat forbids (burler-review-format.md beside burler-template-fixer.md:58), and the fix step never required a test the fixer added or changed to be shown failing with its covered code broken (burler-step-fix.md)."
  - id: F3
    severity: LOW
    class: design
    origin: "lens:code-correctness"
    location: contracts/stencils/burler/burler-step-fix.md:54
    summary: The partial-deferral rule names no disposition for a finding whose change was made but whose messaging part was dropped, and the natural pick, deferred, escalates a BLOCKING finding whose code change landed, the outcome Part 1 reports
    fix: "Replace lines 54-55 with: a `fix` key that asks you to message a session, or to have one record anything, gets that part dropped, since you send no such message; make the rest of its change and give the finding the disposition `fixed-differently`, with a `reason` naming the dropped part. A finding none of whose change you could make is `deferred`, as above. Evidence: internal/shedadapters/escalationfacts.go:146-153 lists every deferred BLOCKING finding for escalation."
  - id: F4
    severity: NIT
    class: consistency
    origin: "lens:code-correctness"
    location: contracts/stencils/burler/burler-step-fix.md:65
    summary: Red-check step 3 orders a git diff check before the commit, while the overlay fix scope's rules tell the fixer to run no git command and never commit
    fix: "Reword step 3 as: Restore the code, and check that only your intended changes remain, with `git diff` where your fix-scope rules let you run git, before the round's commit. Overlay targets are lym state that hold no tests (internal/burlerengine/doc.go:215), so the conflict is literal rather than reached."
---

### [MEDIUM] Closed-scope escalation brief misdirects a No test seam request

**Location:** `internal/shedadapters/bouncerdecision.go#answerRoute`

**Issue:** The new review-format rule raises a parent-record need, such as a `No test seam` entry, as a `decision`-class finding.
In the Code-Review segment `contracts/recipes/jacquard-recipe.yaml:405-412` sets `escalate_decisions` and `scope_closed`, so the Bouncer escalates the finding and `answerRoute`'s closed-scope branch (`bouncerdecision.go:335-338`) tells the parent that `lym loom decision add` refuses, to file the call as a board note, or to rule it in scope.
`internal/loomcli/decision.go:2161-2162` still takes a bug's `No test seam` or `No bug fixed` entry in that window.
Ruling the finding in scope hands it to the next fixer, which the new `burler-step-fix.md:54` rule makes defer it again.
The finding does reach the parent, so the summary's routing claim holds in reach, but the brief it arrives in points away from the one record it asks for.
The parent's own prompt names the exception, which softens this; the class is `decision` because the record's `No test seam` entry confines the task to stencil wording, while the brief is filled in Go.

### [MEDIUM] No Root-Cause trailer on the range

**Location:** `contracts/stencils/burler/burler-review-format.md:46`

**Issue:** The amended entry asks to fix two defects and carries a `No test seam` added entry, which marks it a bug entry.
`git log bf67eead8..HEAD` shows one commit, `5fc66041e`, with no `Root-Cause:` trailer.

### [LOW] Partial deferral leaves the finding's disposition open

**Location:** `contracts/stencils/burler/burler-step-fix.md:54`

**Issue:** The fixer-report holds one disposition per finding (`burler-step-fix.md:107-113`).
The new line defers "that part" and has the fixer make the rest, without saying which disposition the finding takes.
`deferred` lists a BLOCKING finding for escalation (`escalationfacts.go:146-153`) even though its change landed, which is the incident Part 1 of the entry describes.
The review-format rule makes such a `fix` key rare, so this is the fallback path.

### [NIT] Red-check step 3 assumes git

**Location:** `contracts/stencils/burler/burler-step-fix.md:65`

**Issue:** `fixScopeRules`' overlay text (`internal/burlerengine/prompt.go:372-380`) forbids every git command, while step 3 orders `git diff` before a commit.
Overlay targets hold no tests, so no round reaches this today.

## Rejected

- code-affected-set F1's class `consistency` for the closed-scope brief: kept as F1 with class `decision`, since the only change that removes it is Go code the record's added entry rules out.
- code-affected-set F2's severity LOW for the overlay `git diff` conflict: kept as F4 at NIT, since overlay targets hold no tests and the rule never fires there.
- A compile error from breaking the covered code reading as a red result: the step asks for a report showing the test ran and failed, and a package that does not compile shows no test run; the correctness lens raised it as no finding either.
- The no-gate fallback naming the untested test in the list of changes while `burler-template-fixer.md:49` names the refusal in the deferred section: the two name different things, the test and the refusal, and do not conflict.
- Contradictory message orders: no burler stencil tells a seat both to send and not to send a message, since `burler-template-fixer.md:58` keeps the one flag and the new rules forbid only messages a `fix` key asks for.
- Merge danger: the door `two-way` and blast radius `burler` hold, since the diff changes stencil wording only, with no record format, config meaning or outward push.
