# Split the cost report's spend by role and model

`report cost` priced landed runs only per recipe, profile and stored-record cell.
It could not say which role or model the money went to.
It now also splits the same landed runs' spend three ways: by session role, by model, and by role and model together.

Each group carries:

- `runs`: the landed runs holding a session of the group, whether or not its cost is known;
- `cost_usd`: the sum of the group's known session costs;
- `share`: that cost over the window's known spend, null when the window holds no known spend;
- `mean_usd`: the cost over `runs`;
- `unpriced_sessions`: the group's sessions of unknown cost, which add no dollars.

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
  A session record whose `models` list is set counts each entry's cost under that model, and under the session's role.
  Any other session counts its own `model` and `cost_usd`.
  All three splits then sum the same parts and so share one window total.
- **No minimum run count hides a group.**
  `report.cost_min_runs` keeps applying to the cells only.
  A split group is a plain sum, with no fit that a small sample would make misleading.

## Tests

`TestComputeCostSplitsSpendByRoleAndModel` builds two landed runs and one cancelled run.
Their sessions cover two roles, two models, a multi-model session and an unpriced session.
The test checks each split's groups, order, runs, costs, shares, means and unpriced counts.
The cancelled run is checked to stay out of every split.

## Merge danger

**Door:** two-way
**Blast radius:** report
