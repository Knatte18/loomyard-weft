# State the rules for changing code once

Each rule for changing code now has one owning text, and every stencil that restated it includes that text instead.
The rules covered are the implementer's per-card rules and report fields, the gate fixers' fix, leave and commit rules,
the fan rules for saving lens reports and judging findings, the twill writer-fork resume rules,
the darn writer's measurement and docs-and-commits rules, and three small shared passages for waiting on a command,
running shell commands from the worktree root, and learning an external tool's behavior.
Copies in the arbiter's and the Bouncer's texts are among those replaced.

## What changes

New fragments, each registered in `contracts/stencils/stencils.go` and pinned by the job-text tests in `contracts/stencils`:

- `implementer-fragment-card` and `implementer-fragment-report-fields`, included by the Webster implementer body and the Weaver batch prompt.
  Each keeps only what its own implementer does, such as Webster's scope guard or Weaver's journal reads.
- `gatefix-fragment-fix-rules`, `gatefix-fragment-what-to-leave` and `gatefix-fragment-commit-rules`, included by the gate fixer bodies.
- `fan-fragment-run` and `fan-fragment-dispositions`, included by the twill directive, the twill critical judge,
  and Burler's fix step, fix self-check, fanned cluster rules and assistant cluster rules.
  `fan-fragment-run` takes a `{{.fan_member}}` marker, filled with `fork`, or `subagent` for the assistant's cluster rules.
  The wait sentence stays in each fork includer, since the assistant waits another way.
- `twill-fragment-writer-fork-resume`, the end both twill writer-fork stencils share.
- `darn-fragment-measurements` and `darn-fragment-docs-and-commits`.
  The two darn make-change heads keep their test items, and `makeChangeList` in `internal/darnengine/spec.go`
  joins head, measurements and docs-and-commits into the writer's Step 4 list.
- `loom-fragment-external-tools` and `loom-fragment-worktree-root`.
- An `await-ready` engine block per engine, which a stencil pulls in right after the wait command it names.

Other edits:

- The edit directive of both engines gains a rule never to start a background or detached process from the shell.
- The shell guard's gate rule in `internal/shellguard/rows.go` gains the sentences saying what a changed-tree answer and a skipped-tests line mean.
  Both raw-run rows carry them, so a refused call names the way forward.
- `internal/burlerengine` and `internal/twilldirective` pass the new `fan_member` value, and `internal/weaverengine/render.go` passes `worktree_root`.
- The golden settings file under `internal/shuttleengine/claudeengine/testdata` is regenerated for the longer guard text.
- `docs/research/one-instruction-per-job.md` and its README record that these jobs are done.
- `contracts/specs/implementer-spec.md` names the two implementer fragments.

## Design decisions

- Weaver reports `OK` only when every test run passed, and Webster still lists unrelated failures and reports `OK`.
  The Weaver batch states this and its reason.
  Letting Weaver report `OK` over failures its cards did not cause would change the verdict logic in `internal/weaverengine`,
  which is outside this change.
- The twill writer-fork pair stays two stencils, sharing only the resume rules.
  The validator's steps differ in five places,
  and merging the pair behind a marker would move instruction text into Go strings that the repeated-line scan cannot read.
  The 8 lines the two still share stay pinned in the repeated-line list in `contracts/stencils/jobtexts_list_test.go`.

## To check by hand

- `contracts/stencils/burler/burler-fix-self-check.md`, step 4: it should point at the dispositions and restate none of them.
- `contracts/stencils/twill/twill-judge-critical.md`: render the directive and read it in order.
  The dispositions block stands above step 4, and the closing step `6.` must follow step 5, not read as a fourth disposition.
- `contracts/stencils/burler/burler-assist-cluster-fan.md`: the include of `fan-fragment-run` reads right for subagents,
  with the wait coming from the assistant's own fan block.
- `contracts/stencils/weaver/weaver-template-batch.md`, the status bullet: its reason for staying stricter than Webster.
- Follow-up outside this change: Weaver reporting `OK` over unrelated failures.

## Merge danger

**Door:** two-way
**Blast radius:** prompts
