```yaml
lens: code-affected-set
outcome: reported
```

Task: the code-affected-set lens, covering what the diff forces outside the lines it touches.

**Affected set, per change**

- **`fixerOutcome.startHead` renamed to `taskHead`** (`internal/landingshed/fixerrun.go:83-84`). It is read only by `haltReason` (`fixerrun.go:423-424`) and by the outcome rows in `fixerrun_test.go`. A grep for `startHead` finds only `internal/hardenshed/round.go:130,177-179`, which is an unrelated method. Covered.
- **Pushed-end halt reason and way forward reworded** (`fixerrun.go:423-424`). The text is asserted only at `fixerrun_test.go:380-384`, and that row is updated. A grep for "moved during the fixer session" and "landing stop: the remote ref" finds no spec, doc, stencil or fixture outside `fixerrun.go` and its test. Covered.
- **Ancestry error text, "predates the fixer session" → "whether the task head holds"** (`fixerrun.go:196`). It is asserted at `fixerrun_test.go:547` and updated there. The grep finds no other reader. Covered.
- **Excused-move log message and `taskHead` log key** (`fixerrun.go:200`). No code or test reads this log line. Covered.
- **Rule prose, old rule replaced**: `internal/landingshed/doc.go:79-81`, the `fixerEndPushed` comment at `fixerrun.go:60-61`, and the `run` doc at `fixerrun.go:111-114`. A grep for "the session started from" and "session started from lacks" across `internal`, `contracts`, `docs`, `pattern` and `PATTERN.md` finds no remaining statement of the old rule. `pattern/PATTERN-landing.md` and the landing specs (`landing-fixer-report-spec.md`, `landing-fix-review-spec.md`) say nothing about the remote-ref move rule. Covered.
- **`TaskHead` read moved from before the session to after it, and only when the remote ref moved** (`fixerrun.go:189-192`). Both callers, `parentalign.go:394` and `finalize.go:1375`, take only the outcome, the record and the error, so the timing change is not visible to them. The other `TaskHead` readers make their own reads and do not share this value: `finalize_pr.go:398,477` and `finalize_batch.go:50,260`. The `Deps.TaskHead` comment at `deps.go:284-287` is unchanged and stays true. Covered.
- **Fixer stencil: never-push line now states it overrides the editing passage** (`contracts/stencils/landing/landing-template-fixer.md:46`).
  - Both engines' editing passages carry the permission it overrides: Claude's `edit-directive.md` ("You may push your own worktree's commits") and Codex's `edit-directive.md` ("Pushing your own worktree's commits is allowed").
  - The other landing prompts have no such conflict:
    - `landing-template-pr-review.md:48` already says "Never push … your settings deny them too".
    - `landing-template-fix-review.md:44` says "no push".
    - `landing-template-conflict.md:39` says "Never run `git`".
    - `landing-template-describe.md:84` says "Never commit".
  - No Go test pins the stencil line. A grep for "whatever the editing passage" and "lym pushes the task branch" finds only an unrelated shellguard message at `internal/shellguard/rows.go:580`.
  - The marker `{{.edit_directive}}` renders at line 16, above the Rules section, so the line's "above" holds.
  - Covered.
- **Commit messages and departures** (`git log cf0119f0..HEAD`). `560aae295` carries a `Root-Cause:` trailer that names the defect the diff removes: ancestry tested against the head read before the session. No commit carries a `Pattern-Departure:` trailer or a `Loosened-Check:` trailer, and I found no departure that needs one. Covered.
- **Declared PATTERN changes**: the directive declares none, so nothing is owed.
- **Repository rules**:
  - `PATTERN-refusal-way-forward`: the halt's way forward is still named and still tested at `fixerrun_test.go:383-384,511`, and the stencil line names no denied step as a way forward.
  - `PATTERN-run-records`: no record writer changed.
  - Covered.

**Findings**

None.

**Tool calls**

1. Grep for `startHead`, "the session started from", "predates the fixer session" and "Never push" across the repo. The manifest's earlier grep excluded test files and did not search for these exact old strings or for never-push wording in other stencils.
2. Grep for other readers of `fixerEndPushed` and the halt text, plus the fixer passages of `pattern/PATTERN-landing.md`, `pattern/PATTERN-pair-remote.md` and the landing specs. None of these rule documents were in the manifest.
3. Grep for a test pinning the new stencil line, and for shellguard's push refusal. This checked whether a test or a guard reads the changed stencil wording, which the manifest did not cover.
