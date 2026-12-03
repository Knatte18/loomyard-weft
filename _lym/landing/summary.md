# Full autonomy releases triaged bug fixes; timed calls pin one host

Under `beam.autonomy: full` the orchestrator still put the dobby's bug triage to the operator and waited for a release,
because the board policy said only the operator releases a task.
Full autonomy means no stop for approval, so the triage path now runs to a release on its own.
Separately, a writer's timed measurement runs could land on different hosts under `beam.gate_host: auto`, which made their timings incomparable.

## Full-autonomy triage

- `internal/dobbyengine/triage.go`: the `[dobby triage]` line now reads
  `bug notes to bundle into darn tasks and release yourself, then report: …` in place of `bug notes for triage: …`.
  The line goes out only under `full`, so it asks for the release, never for a proposal.
- `contracts/orchrole/role-autonomy.md`, Triage of bug notes:
  the orchestrator proposes no bundle and waits for no approval,
  and after each release posts one line opening `[operator] released <slug>:` naming the notes the task bundles.
  Every other task, such as motif or project work, stays the operator's call.
  Reaching Slack lists the released line among the notices also posted to Slack.
- `internal/heddleengine/board-policy.md`: the full-autonomy exception now says the bundling is by package,
  takes no proposal and no approval, and is reported afterwards;
  the explicit-go-ahead rule for releases is scoped to "outside that exception".
- `internal/creelengine/slackpost.go`: `released` joins `slackKindPhrases`,
  so the Slack post's event record reads the slug from the new line.
- `internal/dobbyengine/doc.go` and `docs/overview.md` describe the triage line's new ask.

## Timed measurement calls

Both Step 4 rules of the darn writer's prompt (`contracts/stencils/darn/darn-fragment-make-change.md` and `-gated.md`)
now say every timed measurement call passes `--host local`, or one `--host` value on every run whose times are compared.

## Design decisions

- The released report is an `[operator]` line, like the held and merge-ready notices, rather than a severe halt:
  it informs the operator and asks for nothing.
- The dry-lane notice's way forward, "propose the next task to the operator", is left as it is.
  Picking the next task of a project is the operator's call this change keeps, not bug triage.

## Tests

- `TestOpeningSlug` in `internal/creelengine/slackpost_test.go` gains a `Released` row.
- `TestDarnSpec` in `internal/darnengine/spec_test.go` checks the host-pin sentence in both the ungated and the gated Step 4.
- The existing triage tests in `internal/dobbyengine/intake_test.go` match the line by its prefix and listed items,
  so they cover the new wording unchanged.

## Merge danger

**Door:** two-way
**Blast radius:** orch
