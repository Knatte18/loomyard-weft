# Rewrite the doc files, the last part of the repository rewrite

`repo-rewrite-scribe` · Task · enhancement, docs · draft

Depends on: [`rewrite-part-1`](design-rewrite-part-1.md), [`rewrite-part-2`](design-rewrite-part-2.md), [`rewrite-part-3`](design-rewrite-part-3.md), [`rewrite-part-4`](design-rewrite-part-4.md), [`rewrite-part-5`](design-rewrite-part-5.md), [`rewrite-part-6`](design-rewrite-part-6.md), [`rewrite-part-7`](design-rewrite-part-7.md), [`rewrite-part-8`](design-rewrite-part-8.md), [`rewrite-check-layout`](design-rewrite-check-layout.md), [`pilot-comment-contradictions`](design-pilot-comment-contradictions.md)

## Operator decision (2026-12-24)

This task stays a draft until the operator says when it starts.
No offer or empty queue releases it.

## What is rewritten

This table is the one record of how far the rewrite has come. The orch updates it when a part is released and when it lands.
A part counts as done only once it has landed; everything not named here is left.

| Part | Paths | Rounds | State |
| --- | --- | --- | --- |
| First pilot | `internal/shuttleengine/send.go` | `short`, `long` | landed, `37802ef94` |
| First pilot, one round only, so taken again | `internal/termwindow`, `internal/friction`, `internal/state`, and single files of `internal/hubevents`, `internal/mergeresolve` and `internal/reedengine` | one | landed, `37802ef94` |
| `rewrite-pilot-2` | `internal/weaverengine`, `internal/kwinplace`, `internal/yamlengine`, `internal/discussionparser` | `short`, `long` | landed, `1efd3d887` |
| `rewrite-part-1` | `internal/gatecli`, `internal/boardengine`, `internal/boardcli`, `internal/creelengine`, `internal/creelcli`, `internal/slackengine`, `internal/reportengine`, `internal/driftengine` | `short`, `long` | released, not landed |
| `rewrite-part-2` | `loomcli`, `dobbyengine`, `battencli` and `landingshed` under `internal` | `short`, `long` | released, not landed |
| `rewrite-part-3` | `shuttleengine`, `shuttlecli`, `reedengine` and `reedcli` under `internal` | `short`, `long` | released, not landed |
| `rewrite-part-4` | the four fabric packages and six shed packages, listed in its body | `short`, `long` | released, not landed |
| `rewrite-part-5` | thirteen packages from `planparser` to `sheddriver`, listed in its body | `short`, `long` | released, not landed |
| `rewrite-part-6` | the other packages under `internal`, `actioncli` to `loggerconfig` | `short`, `long` | released, not landed |
| `rewrite-part-7` | the other packages under `internal`, `loomcore` to `weftname` | `short`, `long` | released, not landed |
| `rewrite-part-8` | `lymnet`, `cmd`, `tools`, `sandbox`, `internal/peercli`, and the Go files of `contracts` | `short`, `long` | released, not landed |
| Left out | `internal/rewriteengine` and `internal/rewritecli`, which `rewrite-check-layout` changes | none | left for this task |
| Doc files | none yet | `doc` | not started |

## Goal

Rewrite this repository's docstrings, comments and doc files as a whole, to the writing rules of its skills.
You are the coordinator: leads and workers do the rewriting.

Read `_bolt/_lym/specs/rewrite/rewrite-coordinator-spec.md` in full before anything else; the path starts at the hub, the directory this worktree lies in.
It is your instruction for the rewrite, with the settings and exceptions below.

## Settled with the operator

These settle the spec's section 1. Ask about none of them again.
Send any other question to the orch by creel mail, and go on with the areas it does not hold.

- **Rounds:** `short`, then `long`, for the two packages the table leaves out; then `doc` for the doc files.
- **Model:** Sonnet for everything (2026-12-24). Give `divide` `--model 'sonnet[medium]' --target 120000 --rate 2.5` for `short` and `long`,
  and the defaults for `doc`.
- **Focus:** none beyond the skills.
- **Not every fact has to be kept.** Set right by hand only false claims, and lost warnings with their reason.
- **Your own context:** you only organise. Start leads and checkers, commit each area, keep the tally and mail the orch.
  When a lead ends, a fresh checker on `sonnet[medium]`, one per area, does everything between the lead's report and your commit:
  gofmt and its diff, the readers, checking their findings against the code, and the corrections.
  It writes the details to a file under `.scratch/rewrite/` and answers you in at most ten lines.
  Read no source file, diff or full report yourself, except for a point a checker could not settle.
- **Leads:** four at once. Go up to six when the first hour shows no usage-limit or rate-limit error and the machine has memory to spare.

Leave out of `short` and `long`:

- test fixtures, and every `testdata` directory;
- `docs/research` and `docs/benchmarks`, which are records;
- every path the table above gives both `short` and `long`.

## Exceptions to the spec

- `short` and `long` are piloted and approved, so skip section 2 for them.
  Divide each over the whole repository, and start four leads at once from the first area on.
- `lym rewrite check` does not see broken layout: in the pilot, 7 files passed it that gofmt had to repair.
  Before you commit an area, run gofmt on its Go files, and read the diff of each file gofmt changed for an edited code line.
- Nothing else is to land while you work, so the parent needs taking in only when it has moved.

## The doc round

It is not piloted, so its section 2 holds.
Leave out `docs/research`, `docs/benchmarks` and `docs/quarry-holistic-fix-log.md`, which are records.
Leave out `contracts/stencils`, `contracts/specs`, `contracts/orchrole` and `plugins` too: they instruct agents, so a change of wording can change behaviour.
Run a pilot over a few files once `long` is committed, commit it, and mail the orch its commit and your findings.
Start the rest of the round only when the orch passes on the operator's approval.

## Usage limits

When an agent meets a usage limit, start no new agent on that account and mail the orch at once: the operator can lift it.
Never go over to an API key.
Work already done stays: a block that passes its check is not run again.

## What to report

Mail the orch when the first hour is over, when each round is committed, and on anything that stops the leads.
Give the areas done and left, the errors in the random samples by kind, any limit error, and the cost at list price.
Put the same in the change description.

The final gate asks for a lower recorded length in `cmd/lym/filelength_test.go` for each listed file that got shorter.
Write the leads' lists of comments the code contradicts into one file, and mail the orch its path before the task ends.
The task ends on the operator's word, which the orch passes on.
