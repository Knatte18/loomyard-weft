# Split the cost report's spend by role and model

`report cost` priced landed runs only per recipe, profile and stored-record cell.
It could not say which role or model the money went to.
It now also splits the same landed runs' spend three ways: by session role, by model, and by role and model together.

Each group carries:

- `runs`: the landed runs holding a session of the group, whether or not its cost is known;
- `cost_usd`: the group's known cost;
- `share`: that cost over the window's known spend, null when the window holds no known spend;
- `mean_usd`: `cost_usd` over `runs`;
- `unpriced_sessions`: the group's sessions with a part of unknown cost in that group.

Groups are listed highest cost first.
The JSON envelope gains `by_role`, `by_model` and `by_role_model`.
The markdown output adds three tables after the cell table.
The split reads the same tags, window (`--since` included) and landed test as the cells.
The cell computation is unchanged.

## Design decisions

- **Forks count under the session that spawned them.**
  A session's usage record already includes its forks' tokens and cost, and it names no fork.
  Counting a fork under its own role would need a new usage-record field and new role names, so it is left out of this change.
  Lens and check forks therefore show inside the role of the session that spawned them.
- **A multi-model session is cut by model.**
  A session record with a `models` list counts each entry's cost under that model, and under the session's role.
  Any other session counts its own `model` and `cost_usd`.
  All three splits sum the same parts and so share one window total.
- **The split can total more than the cells.**
  A known cost adds its dollars even when another cost of the same run is unknown, while such a run gives the cells no dollar figure.
- **The two means differ.**
  The split's mean divides by every run the group appears in, unpriced sessions included.
  A group that is mostly unpriced therefore shows a low mean.
- **No minimum run count hides a group.**
  `report.cost_min_runs` keeps applying to the cells only.
  The split applies no minimum, so a group seen in a single run still shows its mean.

## Tests

`TestComputeCostSplitsSpendByRoleAndModel` builds two landed runs and one cancelled run.
Their sessions cover two roles, two models, a fully priced multi-model session and an unpriced session.
The test checks each split's groups, order, runs, costs, shares, means and unpriced counts, and that the cancelled run stays out.

## To check by hand

- Partly priced sessions, where a multi-model session has some `models` entries priced and others not.
  The priced entries add their dollars while the session counts as unpriced in the groups holding an unpriced part.
  Check that the wording in `internal/reportengine/doc.go`, the `CostShare` comment in `internal/reportengine/costsplit.go`
  and the help in `internal/reportcli/cost.go` matches `addRun`.
  No test covers this case.

## Merge danger

**Door:** two-way
**Blast radius:** report
