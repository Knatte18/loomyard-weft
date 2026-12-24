# Rewrite the comments of the repository: internal packages l to z, lymnet, commands and tools

`rewrite-part-7` · Task · enhancement · draft

Depends on: [`rewrite-part-3`](design-rewrite-part-3.md)

## Paths

Give `divide` an `--include` for each of these, and nothing else:

- `internal/loomcore`
- `internal/loomrecipe`
- `internal/lymcwd`
- `internal/lymdirs`
- `internal/lymtemp`
- `internal/machinecli`
- `internal/machinename`
- `internal/machinesetup`
- `internal/mergeresolve`
- `internal/modelspec`
- `internal/netstate`
- `internal/notebooklint`
- `internal/operatoragent`
- `internal/orchroute`
- `internal/output`
- `internal/parentdirective`
- `internal/parentlock`
- `internal/partsparser`
- `internal/pattern`
- `internal/patternlint`
- `internal/pauserecord`
- `internal/pawlengine`
- `internal/planindex`
- `internal/preflight`
- `internal/preflightshed`
- `internal/proc`
- `internal/pullrequest`
- `internal/pushledger`
- `internal/pythonimpact`
- `internal/quarrycli`
- `internal/raddleparser`
- `internal/relayengine`
- `internal/reportcli`
- `internal/reportconfig`
- `internal/retrocli`
- `internal/retroengine`
- `internal/reviewbudget`
- `internal/reviewcli`
- `internal/reviewtask`
- `internal/runfsm`
- `internal/runplan`
- `internal/runproc`
- `internal/runprofile`
- `internal/runpusher`
- `internal/rustimpact`
- `internal/samplerengine`
- `internal/sandboxcli`
- `internal/sandboxhub`
- `internal/seatengine`
- `internal/secretpath`
- `internal/segmentcolor`
- `internal/selfexec`
- `internal/selfreportcli`
- `internal/selfreportengine`
- `internal/shedarbiter`
- `internal/shedbuild`
- `internal/shedcli`
- `internal/shedrun`
- `internal/shedtransient`
- `internal/shedworktree`
- `internal/shell`
- `internal/shellguard`
- `internal/shortcutcli`
- `internal/shuttleengines`
- `internal/shuttleparity`
- `internal/slackcli`
- `internal/sleepjournal`
- `internal/sourceformat`
- `internal/specverb`
- `internal/standalonegeom`
- `internal/standalonestate`
- `internal/state`
- `internal/statuscommit`
- `internal/statuspane`
- `internal/stencil`
- `internal/stencilcli`
- `internal/stencilsource`
- `internal/stencilstore`
- `internal/stopclass`
- `internal/summaryparser`
- `internal/tendercli`
- `internal/tenderengine`
- `internal/termwindow`
- `internal/testcost`
- `internal/testcover`
- `internal/testreach`
- `internal/tierlint`
- `internal/toolfloor`
- `internal/triageagent`
- `internal/twilldirective`
- `internal/typescriptimpact`
- `internal/unusedimports`
- `internal/verifyrun`
- `internal/verifytree`
- `internal/versioncli`
- `internal/viewcli`
- `internal/viewconfig`
- `internal/vscode`
- `internal/weavercli`
- `internal/weftname`
- `lymnet`
- `cmd`
- `tools`
- `sandbox`
- `contracts`
- `internal/peercli`

Of `contracts`, take the Go files alone: its stencils, specs and recipes instruct agents.

Exclude test fixtures and every `testdata` directory. Other runs work in other packages at the same time.

## Goal

Rewrite the comments and docstrings of these paths to the writing rules of the skills.
It is one part of the rewrite of the whole repository; `repo-rewrite-scribe` holds the table of the parts.
You are the coordinator: leads and workers do the work.

Read `_bolt/_lym/specs/rewrite/rewrite-coordinator-spec.md` in full before anything else; the path starts at the hub, the directory this worktree lies in.
It is your instruction, with the settings and exceptions below.

## Settled with the operator

These settle the spec's section 1. Ask about none of them again.
Send any other question to the orch by creel mail, and go on with the areas it does not hold.

- **Rounds:** `short`, then `long`. No `doc` round. Both are piloted and approved, so skip section 2.
- **Model:** Sonnet for everything (2026-12-24). Give `divide` `--model 'sonnet[medium]' --target 120000 --rate 2.5` in both rounds.
  Leads run on `sonnet[medium]` too.
- **Not every fact has to be kept, and small errors in comments are accepted** (operator, 2026-12-24).
  Sonnet rewrites in one shot: no block gets a reviewer, also where its `review` is not null, and nothing reads the comments afterwards.
  Leave a comment the code contradicts as it is.
- **Leads:** at most three at once, since another part runs on the other account and agents at once are limited.
  Go down when an agent meets a rate limit, or the machine has less than 4 GB of memory available.
- **Focus:** these three lines, word for word, in every worker's prompt:
  - `Where a rule has you leave out how a function fails, leave the sentence out: never turn "refuses X" into "the caller must" or "never".`
  - `Keep each qualifier that limits a claim to one case.`
  - `Every code line stays on a line of its own, unchanged: never join a func line or a declaration to the text beside it, and never delete one.`

## You only organise

Your own context stays small: the coordinator of the first part passed 320,000 tokens by checking and correcting itself.

- You start leads, commit each area, keep the tally and mail the orch.
  Read no source file, diff or full report yourself.
- The lead runs `lym rewrite check` as soon as a block's worker is done. Take the reviewer out of `lead-prompt.md`.
- When a lead ends, run `gofmt -w` on its area's files and compare them with the guard in `cmd/lym/filelength_test.go`, as one command, and commit the area.
  Only a file over its limit, or code gofmt cannot repair, gets one agent, which trims comments, never code.

The first part's scripts and briefs are in `loomyard/.scratch/rewrite-kit/` under the hub.
Copy them to this worktree's `.scratch/rewrite/` and use them, after you have put this worktree's paths in place of `rewrite-part-1`.
`contradicted.sh` ends with one entry that belongs to the first part alone: take it out.

`lym rewrite check` does not see broken layout, which is why gofmt runs.

## Usage limits

When an agent meets a usage limit, start no new agent on that account and mail the orch at once: the operator can lift it.
Never go over to an API key. A block that passed its check is not run again.

## What to report

Mail the orch when each round is committed, when the last lead has ended, and on anything that stops the leads.
Keep the mail short: the areas and blocks, the wall time, the failed checks, limit errors, and the cost at list price by role.
Write the comments a worker reported that the code contradicts into one file, and mail the orch its path.

The final gate asks for a lower recorded length in `cmd/lym/filelength_test.go` for each listed file that got shorter.
Other parts change that file too, so take the parent in before the final gate.
When the final gate is green, mail the orch the closing report and end the task without a further word (operator, 2026-12-24).
