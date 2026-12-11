# Autonomy levels by presence, one overview, and cells the operator can change

`autonomy-presence-levels` · Task · sketch, orch, slack, loom, heddle, docs · starting · Worktree-Create

Decision record: [Sketch](decision-autonomy-presence-levels.md)

## Seen

`lym beam autonomy` prints what each level lets the orch decide.
`halts` and `full` both let the orch settle every run-level call;
they differ mostly in board work, hub config and deploy, which is not what the operator feels at the screen.
Under `halts` the operator still releases raddle's tasks, removes or merges notes and makes tasks.
Under `full` four cells stay with the operator:
setting `beam.autonomy`, ending a pull request's review or landing a beam,
giving an entry a profile or project whose chain sets `beam.autonomy`,
and accepting a review round over an open BLOCKING finding, a red gate or an unreadable input, which holds the run as a knock-off.
The Slack relay posts the orch's replies that open with `[operator]`, and in practice those carry far more than what needs the operator.

## Operator decisions (2026-12-11)

- The levels mean presence.
  `halts` is the level for when the operator sits at the machine, and it must be enough there.
  `full` is only for when the operator is away.
- Only the operator sets the level, by hand; lym never changes it.
- At `halts` the orch settles every run-level call, accepting a review round over an open BLOCKING finding included, and reports it in short afterwards.
  It also does routine board work by standing rules: releasing the tasks raddle filed, filing follow-up notes,
  and making tasks of notes the operator approved.
  The operator is asked, in chat, only about scope, new directions, hub config, heddle and deploy.
- At `full` the orch decides everything it can.
  What neither lym nor the orch can decide goes to Slack, and that item waits for the operator's answer, however many hours that takes;
  everything else goes on meanwhile.
  A Slack post at `full` therefore means the item is urgent.
- At `full` the operator can talk with the orch over Slack or Remote Control, and the level stays `full`;
  a message from the operator is never read as presence.
  Slack carries the operator's messages in to the orch and the orch's replies to them out.
- Slack gets only what needs the operator: the knock-offs and the orch's direct replies to the operator's own messages.
  Today's `[operator]` replies carry much more than that; the change narrows what reaches Slack to those two kinds.

## One overview, and rules the operator can change

The table already has one source: `internal/stopclass/actions.go`.
Code that enforces a cell reads it through `stopclass.Decide`, and `lym beam autonomy` prints it.
Not every cell is enforced in code: some live only as text in the orch's role and the stencils, so the table and the behaviour can drift apart.

- Every cell the table lists is enforced in code through `stopclass.Decide`, or the table says it is enforced by text only and names that text.
- The operator changes a cell through config, never by editing code or text:
  a per-cell override in `beam.yaml`, for example `beam.autonomy_cells.<action>.<level>: orch`.
  The code marks which cells may be overridden and to which deciders; an override outside that is refused.
  The orch's role and stencils render their autonomy lines from the resolved table, so an override reaches them too.
- The overview shows the resolved table, with each overridden cell and the layer it comes from:
  in `lym beam autonomy` and as a readable page the operator can open, such as a section in the Bolt README.

## Open for Discussion

- Which cells of the table move from the operator to the orch at `halts`, cell by cell.
- How much the orch reports of what it settles itself, at `halts` in chat and at `full` afterwards.
- Whether an item waiting on the operator at `full` holds only itself or also the run it concerns.
- How Slack tells a knock-off apart from a reply, and how an operator answer on Slack reaches the waiting item.
- Which cells may be overridden, the shape of the override key, and where the readable overview lives.

The accept over an open BLOCKING finding at `full`, held today, moves to the orch at both `halts` and `full`.
