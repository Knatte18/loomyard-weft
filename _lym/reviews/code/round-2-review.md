---
verdict: APPROVED
prior:
  - id: F1
    status: resolved
    answer: "A ReadOnly spec now adds RequirementReadOnly in Runner.checkRequirementsAtStart (requires.go), which Runner.start runs before Prepare. The answerer's runnerAgentShuttle reaches it through StartGated, and only claudeengine's Supports meets the requirement. A Codex beam.answerer is therefore refused at start, offerAnswerer reports false and the question goes to the orch. shuttleparity.Unmet lists the same requirement, so the parity producer is not compared on the Codex edit deny. The PATTERN-engine-parity bullet matches the code and follows the fork-deny precedent. The PATTERN.md entry text is unchanged."
  - id: F2
    status: resolved
    answer: "relayAnswer hands the question on with the refusal and the answer when creelengine.IsDaemonRefusal holds. TestModule_AnswersAQuestionAtFull pins the refused reply's forward."
  - id: F3
    status: resolved
    answer: "autonomy-kind-question.md and autonomy-kind-chase.md no longer branch on the orch's level. closingStencilOf picks autonomy-question-narrow, autonomy-chase-posted or autonomy-chase-relayed through stopclass.Decide. A grep of contracts/orchrole and contracts/stencils/autonomy finds no line asking the orch for its own level."
  - id: F4
    status: resolved
    answer: "autonomy-kind-gate-hold.md carries the three rules. The overview's no-ask line is gone, which is the second option the fix offered."
  - id: F5
    status: resolved
    answer: "The Merge danger section reads one-way and hub."
  - id: F6
    status: resolved
    answer: "TestModule_AnswersAQuestionAtFull covers the restarted module's relay and the run that left the dobby (stopped guid-6, settled unanswered)."
  - id: F7
    status: resolved
    answer: "offerAnswerer reads the relay record and returns true without a second start when record.Answerers holds the id."
  - id: F8
    status: resolved
    answer: "The HandOn branch now sits below the original-state and run-left checks. addForward deletes the answerer entry in the same record write that records the forward, so a hand-on that went out is not sent again from the answerer entry."
  - id: F9
    status: resolved
    answer: "readOnlyWritePattern reads the word after >& with spaces allowed and passes only a digit, a dash or /dev/null. The rows for >&out.txt, >& out.txt, >&/dev/null and 2>&1 pin it."
  - id: F10
    status: resolved
    answer: "settleAnswerers returns nil when m.deps.Answerer.Shuttle is nil. Only settleAnswerers reaches answererDeadline and stopAnswerer, and only offerAnswerer, which checks every seam, reaches startAnswerer."
  - id: F11
    status: resolved
    answer: "role-slack.md no longer names a level."
  - id: F12
    status: resolved
    answer: "The buildSettings doc names the edit deny appended after the web hook."
---

# Code review, round 2 (incremental)

Every round-1 finding is resolved, and no change made this round introduces a new BLOCKING defect.

## Focus directives

- **Read-only launch on each engine.**
  On Claude, the Edit, Write, MultiEdit and NotebookEdit tools refuse every path but the verdict file.
  The hook greps the payload for a `file_path` or `notebook_path` JSON string equal to an output file.
  A path that extends the output file is refused, and so is the output file's name quoted inside written content.
  `ReadOnlyWrite_OutputFileNamedInTheContentOnly` and `ReadOnlyWrite_PathExtendingTheOutputFile` pin both cases.
  On Codex, the start is refused before Prepare runs, so no answerer session exists there.
  Shell writes that the rows do not read, such as awk or a script file, still pass.
  The rows' own comments and `Spec.ReadOnly` call this a guardrail, and the Goal asks for edit and write deny rules on the edit tools, which hold.
  `pattern/PATTERN-engine-parity.md` matches the code.
  The `PATTERN.md` entry is not among the declared changes and is unchanged.
  The new bullet describes a Claude-keyed guard and a requirement-gated launch, as the existing `agent-worktree-deny` and `webster-fork-deny` bullets do.
- **Answerer lifecycle.**
  I traced each case:
  - A refused relay hands the question on once.
  - A failed `putAnswerer` at start stops the strand.
  - A restart settles from the relay record.
  - A run that left the dobby is stopped and settled unanswered.
  - A hand-on drops its entry in the same write that records the forward.
  - A module with no shuttle leaves its entries untouched.
- **Read-only write row.**
  The row refuses every `>`, `>>` or `>|` target except `/dev/null`, an fd duplication, and a `>&` followed by a digit, a dash or `/dev/null`.
  It lets through writes behind awk, `curl -o`, wget and a script file, and a redirect after a heredoc operator's line, as the row's comment states.
  `bracketBody` moves a dash among `notWordFrom`'s letters to the end of the bracket, where it cannot open a range.
  For an existing row whose letters held no dash, the bracket and its behaviour are unchanged.
  For a row whose letters held one, the dash had formed a range, and that bug is now fixed.
- **Orch instructions.**
  No line in `contracts/orchrole` or `contracts/stencils/autonomy` asks the orch for its own level.
  The remaining "At `full`" line in `role-run-calls.md:72` describes the arbiter, and this round did not change it.

## Rejected

- In `relayAnswer`, suppose `Reply` succeeds and the following `removeAnswerer` write fails.
  On the next tick, `originalStateOf` still reads the original as held, since it reads no reply event, and the answer is relayed again.
  If creel refuses that second reply, the question is handed on to the orch.
  This needs a failed local relay-record write right after a successful reply.
  The same retry shape exists in the module's other relay paths, and it loses or corrupts no record.
  An incremental round raises only BLOCKING findings, so I record it here and raise no finding.
- role-autonomy.md's rule to take the narrower reading on a design call the arbiter hands on at `full` was dropped.
  The new closing rule covers only a forwarded question, not a run notice.
  This is not BLOCKING, and it falls under the scope that round 1's F4 covered, so I raise no new finding in this incremental round.
