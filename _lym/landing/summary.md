# Hub view Runs layout with a Go markdown renderer

The hub view gains a `Runs` layout: a run list over three panels on the selected run, its rows, its halts and its tracked records.
Markdown is now rendered on the server, in Go, by one renderer the record pages use and the Board layout will reuse.

## What changes

- **Markdown renderer** (`internal/hubview/markdown.go`).
  goldmark becomes a direct module dependency, v1.8.7; it was an indirect one at v1.4.13.
  It is built without its unsafe option, so raw HTML is dropped and links of a dangerous scheme lose their target.
  Table alignment renders as an `align` attribute, since the view's Content-Security-Policy admits no `style` attribute.
- **`runs` panel** (smallest 6×2).
  It lists the hub's runs with state, name, title, recipe, beam, row strip, current row, time at that row and owner machine.
  State chips filter it, `in flight` by default, which leaves out queued, parked, landed and cancelled runs.
  Recipe and beam pickers narrow it further, and each column head sorts it; the default sort is time at row, longest first.
  Each filter, the sort and the selected run are query parameters (`runs-state`, `runs-recipe`, `runs-beam`, `runs-sort`, `run`).
  A bookmark therefore keeps the view.
  The smallest tile drops title, beam and machine and folds the chips into a picker.
- **`run-rows` panel** (smallest 6×3).
  It draws the row strip as SVG: one box per recipe row, coloured done, current in the run state's colour, or not reached.
  Under the strip is one line per row the run reached.
  Each line gives the start, time taken, latest outcome with its halt count, repeats, the gate's re-prompt count and the review round.
  A bar on a shared time axis holds the row's gate spans and a tick per halt, each with a `<title>` tooltip.
  The rows not reached are named on one line.
  The title bar holds `pause` before or after a row, `resume`, `goto`, `decision` and `cancel`, which asks to confirm.
  `resume` is disabled with the act rule's refusal as its tooltip.
  Every action but `cancel` is disabled while the task worktree is not on this machine, and all of them for a run another machine owns.
  The smallest tile drops the axis, folds all but the last four rows, and folds the actions into a `⋯` menu.
- **`run-halts` panel** (4×2).
  It lists every halt of the history, newest first, with its class and settler, and how it ended.
  A halt ends with the entry after it: a goto to a row, a resume that names who resumed it, or the run going on.
  A halt with no entry after it is open.
- **`run-records` panel** (smallest 3×2).
  It lists the run's tracked records by kind: decision record and support log, plan and parts, each review round's findings, friction notes and change description.
  A record its recipe has a row for, and that is not written yet, is listed greyed with that row.
  A written record opens at `/h/<shortname>/r/<slug>/<record>` as a page rendered by the markdown renderer.
  That route serves only a record the run's reader lists, so a URL reaches no other file.
- **Run actions.** `run-pause`, `run-resume`, `run-goto`, `run-decision` and `run-cancel` join the action table.
  They are checked against the named run in flight rather than against an inbox item, and their outcome is keyed per run.
- **Links.** The header's run counts link to the run list filtered to that state.
  A dobby notice's run and a session-asking run in the inbox link to that run on the Runs layout.
- **Readers.** `internal/viewcli` now reads more for each run: its child's history, its recipe and rows wherever its task worktree stands, its beam, and the act rule's verdict on a resume.
  It also reads a run's tracked records from its task worktree.
- **Config.** The shipped `view` template gains the `Runs` layout. A hub with its own `view.layouts` keeps its own list.
- `docs/hub-view.md` documents the panels, the parameters, the record route and the new actions.

## Design decisions

- The run detail readers live in `internal/viewcli`, beside the existing run reader, so `internal/hubview` stays free of the hub's record layout.
  That puts a change in `internal/viewcli`, a package the planned scope did not list.
- A run's recipe rows were read only for a halted run, for the inbox's `goto`; now they are read for every run whose task worktree stands here.
  The inbox still offers them on halts alone.
- The review round of a row comes from the `round-<N>-review.md` files under the run's reviews directory.
  It is shown on the Bouncer row whose `run_subdir` names that directory.
- A run another machine owns shows its pushed history in the strip, rows and halts, but no records: its markdown records are read from the local task worktree alone.
- `pause` passes `--by operator`, since `loom pause` takes no `--why`.
- `resume` is disabled from `runfsm.Judge` with the resume's own aside, the shed pause.
  `cancel` needs no such check, since a cancel refuses only a landed run, which has no actions, or one another machine owns, which the owner check covers.

## Tests

- `TestRenderMarkdown_DropsRawHTML` (tier0): raw HTML becomes `<!-- raw HTML omitted -->`, and no script, event handler, `javascript:` link or `style` attribute survives.
- `TestRunsPanels` (tier0) covers each panel against an in-memory hub: the run list's default filter, sort, filters and smallest tile; the strip, row lines, gate and halt marks and disabled resume; the halts' order and endings; the records' links and greyed entries; and the record page's statuses.
- `TestCheckRunAction` (tier0) covers the run actions' arguments, directories and refusals.
- `TestRunPanels_ShowARunsRowsAndRecords` (tier1) seeds a real run halted at Weave in a forged hub.
  It shows the strip and the Weave row from the run's status history.
  The run-records panel shows the decision record the run wrote as a link and the change description greyed at `Describe`.
  The record's page renders its heading and drops its script.
- `TestValidateLayouts` now checks that both shipped layouts validate.

## Merge danger

**Door:** two-way
**Blast radius:** hubview
