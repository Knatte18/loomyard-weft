# Rewrite docs/overview.md and the comments of the last four packages

`repo-rewrite-scribe` · Task · enhancement, docs

Depends on: [`slack-only-answerable`](design-slack-only-answerable.md)

## Operator decision (2026-12-24)

The doc round is split in two, one part per account: this task on A after `rewrite-part-7` takes `docs/overview.md` alone, and `rewrite-docs-2` on B after `rewrite-part-5` takes the other doc files.

## What is rewritten

This table is the one record of how far the rewrite has come. The orch updates it when a part is released and when it lands.
A part counts as done only once it has landed; everything not named here is left.

| Part | Paths | Rounds | State |
| --- | --- | --- | --- |
| First pilot | `internal/shuttleengine/send.go` | `short`, `long` | landed, `37802ef94` |
| First pilot, one round only, so taken again | `internal/termwindow`, `internal/friction`, `internal/state`, and single files of `internal/hubevents`, `internal/mergeresolve` and `internal/reedengine` | one | landed, `37802ef94` |
| `rewrite-pilot-2` | `internal/weaverengine`, `internal/kwinplace`, `internal/yamlengine`, `internal/discussionparser` | `short`, `long` | landed, `1efd3d887` |
| `rewrite-part-1` | `internal/gatecli`, `internal/boardengine`, `internal/boardcli`, `internal/creelengine`, `internal/creelcli`, `internal/slackengine`, `internal/reportengine`, `internal/driftengine` | `short`, `long` | landed, `d7f5aa4d5` |
| `rewrite-part-2` | `loomcli`, `dobbyengine`, `battencli` and `landingshed` under `internal` | `short`, `long` | landed, `63847f4e8` |
| `rewrite-part-3` | `shuttleengine`, `shuttlecli`, `reedengine` and `reedcli` under `internal` | `short`, `long` | landed, `224988666` |
| `rewrite-part-4` | the four fabric packages and six shed packages, listed in its body | `short`, `long` | landed, `152abb974` |
| `rewrite-part-5` | thirteen packages from `planparser` to `sheddriver`, and the other packages under `internal` from `actioncli` to `loggerconfig`, listed in its body | `short`, `long` | landed, `d7143edf0` |
| `rewrite-part-7` | the other packages under `internal` from `loomcore` to `weftname`, `lymnet`, `cmd`, `tools`, `sandbox`, `internal/peercli`, and the Go files of `contracts` | `short`, `long` | landed, `feedfd70c` |
| Left out | `internal/rewriteengine` and `internal/rewritecli`, which `rewrite-check-layout` changes, and `internal/slackcli` and `internal/stopclass`, which `slack-only-answerable` changes | none | left for this task |
| Doc files, this task | `docs/overview.md` | `doc` | released, not landed |
| Doc files, `rewrite-docs-2` | every other doc file outside the rows below, listed in its body | `doc` | landed, `d87bab4c9` |
| Doc files left out | `internal/heddleengine`, the text lym gives agents, and the records and instructions the doc round below names | none | left as they are |

## Goal

Rewrite the comments of the last four packages, and `docs/overview.md`, to the writing rules of the skills.
You are the coordinator: leads and workers do the rewriting.

Read `_bolt/_lym/specs/rewrite/rewrite-coordinator-spec.md` in full before anything else; the path starts at the hub, the directory this worktree lies in.
It is your instruction for the rewrite, with the settings and exceptions below.

## Settled with the operator

These settle the spec's section 1. Ask about none of them again.
Send any other question to the orch by creel mail, and go on with the areas it does not hold.

- **Rounds:** `short`, then `long`, for the four packages the table leaves out; `doc` for `docs/overview.md` runs beside them from the start (operator, 2026-12-25).
- **Model:** Sonnet for everything (2026-12-24). Give `divide` `--model 'sonnet[medium]' --target 120000 --rate 2.5` for `short` and `long`,
  and the defaults for `doc`.
- **Focus:** none beyond the skills.
- **Not every fact has to be kept, and small errors are accepted.** Sonnet rewrites in one shot:
  in `short` and `long` no block gets a reviewer, also where its `review` is not null, and nothing reads the comments afterwards.
  Leave a comment the code contradicts as it is.
- **Your own context:** you only organise. Start leads, commit each area, keep the tally and mail the orch.
  The lead runs `lym rewrite check` as soon as a block's worker is done.
  When a lead ends, run `gofmt -w` on its Go files and compare them with the guard in `cmd/lym/filelength_test.go`, as one command, and commit the area.
  Only a file over its limit, or code gofmt cannot repair, gets one agent, which trims comments, never code.
  Read no source file, diff or full report yourself.
- **Leads:** six at once, from the first area on (operator, 2026-12-24). Go down to three when an agent meets a rate limit, or the machine has less than 4 GB of memory available.

Leave out of `short` and `long`:

- test fixtures, and every `testdata` directory;
- `docs/research` and `docs/benchmarks`, which are records;
- every path the table above gives both `short` and `long`.

## Exceptions to the spec

- `slack-only-answerable` changes `internal/slackcli`, `internal/stopclass` and about twenty lines of `docs/overview.md`, and may land while you work.
  Start with the overview and the packages `internal/rewriteengine` and `internal/rewritecli`.
  Once it has landed, take the parent in, then run `short` and `long` over `internal/slackcli` and `internal/stopclass`.
  Where the overview conflicts, keep what that change says, in the rewritten form.
  When everything else is done before it lands, mail the orch and wait for the answer.
- `short` and `long` are piloted and approved, so skip section 2 for them.
  Give `divide` an `--include` for each of the four packages alone, and start six leads at once from the first area on.
- Other runs land while you work: take the parent in before the final gate.

## The doc round

It is not piloted, and it runs without a stop (operator, 2026-12-24): ask for no approval, and these lines replace section 2 of the spec.
Give `divide doc` an `--include` for `docs/overview.md`, and nothing else.
It is too large for one worker: split it into spans of whole sections of about 60 KB, one worker per span, one after the other.
The other doc files are `rewrite-docs-2`'s, or stay as they are.
Start it at once, beside `short` and `long`: they share no file. Commit each round's files apart.
Rewrite the first span and commit it.
Check in their diff that every link, code block, table and command is whole and no section is lost.
Put what went wrong right in the prompt for the rest, mail the orch the commit and your findings, and go on at once without an answer.
Give each later span the same check of its diff, by one agent, before you commit it.
Restore a span that came out damaged from git, never the spans before it, and rewrite it once more; leave it as it was when that fails too.
The orch settles any question that comes up, in the place of the operator, who is asleep.

## Usage limits

When an agent meets a usage limit, start no new agent on that account and mail the orch at once: the operator can lift it.
Never go over to an API key.
Work already done stays: a block that passes its check is not run again.

## What to report

Mail the orch when the first hour is over, when each round is committed, and on anything that stops the leads.
Give the areas done and left, any limit error, and the cost at list price.
Leave these figures out of the change description.

The final gate asks for a lower recorded length in `cmd/lym/filelength_test.go` for each listed file that got shorter.
Write the leads' lists of comments the code contradicts into one file, and mail the orch its path before the task ends.
When the final gate is green, mail the orch the closing report and end the task without a further word.
