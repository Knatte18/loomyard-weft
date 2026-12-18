# Let the listing hub's orch run `drift defer` on a sandbox hub

The orch of a hub that lists a sandbox hub in `creel.sandbox_hubs` can now run `drift defer` on that sandbox,
both on the host and through the strand broker.
Before, only run sessions of the listing hub could, so a deferral the orch wanted had to be passed on by mail.

Numbered orch roles (`orch-N`) count as orch, and an orch in the prime is admitted.
Every other strand of the listing hub's prime stays refused,
and the permit reaches no hub the listing hub does not list.

## Design decisions

- A row of the `internal/sandboxhub` table can be marked `OrchSends`; only `drift defer` is.
  The judge admits an orch without a task slug, such as the prime's, on such a row alone.
- `drift defer` itself now asks the new `sandboxhub.MayDefer`.
  `RunMayWrite` and `Permits` behave as before, so the other commands that call them admit no orch from the prime.
- `sandboxhub.ReadFacts` takes the whole request, so it reads facts for an orch without a task slug only on a row an orch sends.
- For `sandbox` requests, the strand broker matches the orch role with `agentname.MatchesRole`,
  where it matched `orch` exactly.

## To check

- Through the strand broker, a numbered orch in a task worktree (`<hub>:<slug>:orch-2`) could send every sandbox row.
  It is now refused on every row but `drift defer`, as an unnumbered task orch already was on every row.
- Through the strand broker, an orch in a task worktree (`<hub>:<slug>:orch`) is now admitted for `drift defer`.
- On the host, the sandbox judge still treats any strand with a task slug as a run session,
  so a task worktree's orch may send every row there, unlike through the broker.
- Run `lym sandbox <shortname> drift defer <slug>` from a listing hub's orch, on the host and from inside a tent.
  The added tests cover the judge, the permit and the broker's decision, not a live run or the `drift defer` caller check.

## Merge danger

**Door:** two-way
**Blast radius:** sandbox
