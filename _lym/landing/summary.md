# Hub view: Runs layout with server-side markdown rendering

The hub view gets a `Runs` layout, for seeing what each run of a hub has done and acting on it from the browser.
It tiles four new panels:

- `runs`: the hub's runs, filtered by state, recipe and beam and sorted by a column.
- `run-rows`: the selected run's row strip, one line per row it reached on a time axis, and the actions
  `pause`, `resume`, `goto`, `decision` and `cancel`.
- `run-halts`: the selected run's halts, newest first, with how each ended.
- `run-records`: the selected run's tracked `_lym/` records, each opening as a rendered page at
  `/h/<shortname>/r/<slug>/<record>`, with those not yet written greyed.

The header's run counts now link to the filtered run list,
and a dobby notice or asking session in the inbox links to its run.
`docs/hub-view.md` describes the layout, the record route and the new actions.

## Design decisions

- The selected run and the run list's filters and sort are URL parameters.
- Markdown is rendered in Go by goldmark (a new module dependency), without its unsafe option,
  so raw HTML and links of a dangerous scheme are dropped.
  Table alignment is written as an attribute because the view's Content-Security-Policy admits no `style` attribute.
  `renderMarkdown` in `internal/hubview/markdown.go` is the one renderer, meant for a later Board layout too.
- The record route serves only a record the hub's reader lists for that run,
  and the reader counts only regular files reached by no link that leaves the worktree's `_lym/`.
- A run's records and recipe rows are read from its task worktree on this machine.
  A run another machine owns shows no records and takes no action.
- The run actions go through the existing action table and apply to a run in flight, not to an inbox item.
  Each is checked for ownership and for a local worktree before its arguments;
  `cancel` runs in the prime and needs no task worktree.
- A button the run's state refuses is disabled with the refusal as its tooltip.
  A refusal that depends on what is entered shows when the verb answers.
- The links go to the layout whose URL segment is `runs`, and are plain text on a hub whose layouts have none.
  A hub that sets its own `view.layouts` keeps its list.

## Tests

The new tests cover that rendered markdown drops raw HTML,
that the row strip and row lines come from a run's status history,
and that the records panel links a written record and greys one not yet written.

## To check by hand

- A resumed halt can read as open, in `internal/hubview/runhalts.go`:
  a halt shows as resumed once the run's status reads running,
  but a `pause --before` stop that fires before the resumed run writes a history entry leaves it shown as open.
- State refusals on the run buttons, in `verbRefusals` (`internal/viewcli/runs.go`) and
  `internal/hubview/templates/runrows.html`: compare each disabled button with what its verb refuses.
  `cancel` stays enabled on a cancelling run, since running it again finishes an interrupted cancel.
  `decision` stays enabled once Code-Review has closed the scope,
  where the verb takes only a call that records why the red-first check does not apply, on an entry labelled `bug`,
  and refuses every other decision.
- Run links on a hub with no `Runs` layout, in `hasRunsLayout` (`internal/hubview/runspanel.go`):
  the header counts and inbox runs should be plain text.
  No test covers this.
- No test covers the refusal of a record linked out of `_lym/`, or the tooltip for recipe rows that do not read.
- Open the `Runs` layout in a browser, and confirm that the five-second refresh keeps the values typed or picked
  in the action forms.
  It does not keep an opened menu: with nothing typed or picked, the refresh closes it.

## Merge danger

**Door:** two-way
**Blast radius:** hubview
