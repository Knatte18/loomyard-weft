# Tighten the orch's full-autonomy bug release; pin timed-run hosts

Two instruction fixes, with the small code changes that carry the first.

## The orch releases triaged bug notes without asking

Under `beam.autonomy: full` the orch still proposed the dobby's bug triage to the operator and waited for a release.
The board policy and the orch's autonomy role already excepted full-autonomy triage from the operator's call,
but other board-policy rules and the skill's listed description still read as operator-only,
and the dobby's triage line did not ask for a release.
The instructions now say the orch bundles the listed bug notes into darn tasks by package and releases them
with no proposal and no approval, then reports each release.

- `board-policy.md` extends its Tasks exception to say so, and scopes the operator-only rules under Notes and Tasks to it.
  It also adds, as a second exception, the orch's existing promotion under any autonomy of the Sketch a motif run left.
  The skill's listed description says that release needs a named go-ahead bar the orch's exceptions.
- `role-autonomy.md` says the orch proposes no bundle and waits for no approval.
  After each release it posts a line opening `[operator] released <slug>:` that names the bundled notes,
  and sends it to the Slack relay as it does held, merge-ready and split-ready lines.
- creel's Slack post parser recognises `released` as a kind phrase, so the slug is read from that line; a test row covers it.
- The dobby's `[dobby triage]` line now asks the orch to bundle the notes into darn tasks, release them itself and report.

The triage limits stay: a note whose fix needs more than darn `light` or `solid` stays a note,
and triage makes no motif task, project or raddle split.

## Timed runs pin a host

Both darn make-change stencils, gated and ungated, now tell the writer to pass `--host local` on every timed call,
or one `--host` value on every run whose times are compared.
Without a pin, `beam.gate_host: auto` can spread compared runs across hosts, which forces a repeat.

Closes #375

## To check by hand

- No live run under full autonomy exercised the new triage behaviour, from the `[dobby triage]` line
  through the release to the `[operator] released` line reaching Slack.
- In `internal/heddleengine/board-policy.md`, the Notes rules on bundling notes and on changing the board
  were found to contradict the full-autonomy exception under Tasks.
  Both now name it; check that the wording leaves no operator-only rule that would stop the orch.

## Merge danger

**Door:** two-way
**Blast radius:** instructions
