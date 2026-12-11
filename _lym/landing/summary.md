# Autonomy: move halts and full cells, add per-cell overrides

The settlement table in `internal/stopclass` now says what each level means, and the operator can override single cells of it.
`halts` is for an operator at the machine and `full` is for an operator who is away.
No code or prose changes the level on the operator's behalf, and the orch role no longer drops a task to `halts` around an accept.

## What changes

- Cells move.
  `accept-held`, `scope-note` and `queue-move` read `orch, reports` at `halts`, and `accept-held` reads `orch, reports` at `full` instead of `held`.
  At `full` only `set-autonomy`, `profile-or-project` and `end-review` stay with the operator.
  `resume`, `design-question` and `accept-held` gain `reports`.
- A new row `blocking-escalate` (`none`, `none`, `lym`) covers the Bouncer handing a round past its spent budget with an open BLOCKING finding to the run's parent.
  The Bouncer's one `FullAutonomy` hook splits in two.
  The spent-budget escalation asks `blocking-escalate`, so the Bouncer still escalates at `full` where the orch now takes the accept.
  The hard-cap operator-alone mark asks `accept-held` and is set only where that row reads `held`.
  `ExtraRoundOpen` no longer reads the mark, so `hard-cap-extend` still opens the extra round at `full`.
- Each row carries an enforcement: `code`, or the shipped file whose rule points at the table.
  Each row's unread value is now a verdict (`accept-held`'s is `held`) instead of a level.
- Cell overrides: `beam.autonomy_cells.<action>@<level>: <verdict>`, for example `lym config beam --set autonomy_cells.accept-held@full=held`.
  The key is a Guard-classified per-name map of scalars, so `configengine` carries it and `--layer local` refuses it.
  Per-cell resolution in `internal/dobbyengine` reads the tracked beam.yaml of each beam on the chain whose worktree is on this machine, then the prime's Bolt beam.yaml, nearest first.
  It never reads a task worktree's files, a `run_settings` value or a local or machine layer.
- `stopclass.Decide` takes the reading (level, whether it read, overrides, whether an override place was unread) and answers the resolved cell.
  Every production caller moved to it: `sheddriver`, `arbiterstop`, `slackcli`, `loomcli`, `driftengine`, `dobbyengine`, `shedarbiter`, `orchroute`, `autonomyengine`, `loomengine` and `boardengine`.
- The circling refusal in `internal/loomcli/circling.go` names the `accept-held` override, the unread place and its fix, or the failed level read and the fix of `beam.autonomy`.
  It never names a change of level.
- `lym beam autonomy` and its JSON print the resolved table with the enforcement column.
  Each cell carries its verdict, shipped verdict and source place or unread place.
  The `docs/overview.md` block holds the shipped table in the same columns.
  The board render writes the resolved table of the root to `AUTONOMY.md` in the Bolt checkout, and the README links it.
  `hubgeom.BoardSettingKeys` lists the key, so a `lym config beam` write in the prime re-renders the page.
- Orch role, board-policy and autonomy-stencil prose names rows by id and no longer names levels for a step the table covers.
  The glossary lines for `halts`, full autonomy, knock-off and the new cell override are updated.
  `PATTERN-autonomy-table` and `PATTERN-config-layers` carry the new text.
- The `slack-operator-only` row and every read of it are removed.
  Slack posting is the same at every level: an orch's mail for SLACK is posted, and each turn's final reply goes to the channel while the presence is slack.
  The relay's refusal and notice, the turn-end record and the hook's pending-answer check are gone with it.
  Knock-offs and their reminders are unchanged.

## Design decisions

- An override moves a cell only between the verdicts its row allows at that column, narrowest first: `held`, `operator`, `orch`.
  Rows with a `lym`, `none` or `setting` cell take no override, `blocking-escalate` included.
  `set-autonomy`, `profile-or-project` and `end-review` take none either.
  `accept-held` takes `held` at `full` alone, since only there do the Bouncer and the hold act on it.
- `lym config beam --set` and the post-write config check refuse an override outside that set and name the allowed verdicts.
  A hand-edited refused override is read as unset with a warning and shown as refused by `lym beam autonomy`.
- `lym config beam` refuses a worktree-layer `--set` or `--unset` of `beam.autonomy_cells` from a task strand, naming the operator or the beam's orch as the way forward.
  The check reads the strand name the caller passes, so it guards a mistaken write, not a determined agent.
- When the level reads but an override place does not (unparseable, or a beam absent from this machine), each overridable cell answers its narrowest allowed verdict, so a narrowing override is never lost.
  An unread level answers each row's unread verdict.
- `configChangeNotice` in `internal/landingshed` leaves the key out of the landing notice.
- The orch prompt stays the same at every level and under every override, since the role names rows and reads the resolved cell through `lym beam autonomy`.

## Check by hand

- The override check runs on writes only.
  A file edited by hand to hold a disallowed override is not refused at read time; the lookup reads it as unset and warns.
- A beam head that is off the board cannot be told from a task worktree, so its beam.yaml stays unread.
  A beam on the board is read through its board entry by `TaskSettingChainFromBoard`.
- `internal/loomcli/circling.go` and `contracts/orchrole/role-run-calls.md` are also edited on `main` by commit b9333ae2c; check the merge of those two files.
- The enforcement test counts a `code` row as held when production Go outside `stopclass` references its constant, which does not prove the site asks `Decide`.
  Check that each `code` row's site asks `Decide` and acts on every cell.

## Merge danger

A wrong cell or resolver answer changes who settles stops in every caller of `stopclass.Decide`, which changes signature here,
in the new `beam.autonomy_cells` key and its template entry, and in the Slack relay and turn-end hook, which lose their refusal and turn-end record.
A revert restores all of that code.
The only state the change leaves behind is the `autonomy_cells` entries an operator sets, which an older binary ignores.

**Door:** two-way
**Blast radius:** autonomy
