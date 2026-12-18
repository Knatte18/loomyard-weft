# Let the listing hub's orch defer a drift baseline on its sandbox hub

The orch of a hub that lists a sandbox hub in `creel.sandbox_hubs` may now run `drift defer` on that sandbox hub.
This works on the host, through `lym drift defer` itself or `lym sandbox <shortname> drift defer <slug>`,
and from a tent through the strand broker.
The orch role counts numbered as well, `orch` and `orch-N`, and a prime orch qualifies.
Before this change only a run session of the listing hub, a strand whose name carries a task slug, held the permit,
so the orch was refused and the deferral had to go through a run session.
Every other strand of the listing hub's prime is still refused,
and the permit still reaches no hub the listing hub does not list.

## What changes

- `internal/sandboxhub`
  - `Row` gains `OrchSends`, which marks a row an orch of the owning hub may send. The `drift defer` row is the only one marked.
    `OrchMaySend` and `OrchRows` read the mark.
  - The judge admits an orch of the listing hub on a marked row.
    On any other row it refuses the orch with the same caller refusal a slug-free session gets, which now names the rows an orch may send.
  - `MayDefer` is the deferral's permit: a run session or an orch of a hub whose sandbox list names the hub written.
    `Permits` and `RunMayWrite` are unchanged,
    so config, tender and board writes still admit run sessions alone.
  - `ReadFacts` takes the whole request instead of the target alone.
    It reads an orch's sandbox list and the target's facts only for a row an orch may send.
  - `lym sandbox --help` says which rows an orch sends.
- `internal/driftcli`: `drift defer` checks `sandboxhub.MayDefer` for a caller that is not the run's parent.
  `drift amend` is unchanged.
- `internal/strandbroker`: a sandbox request from an orch, numbered or not, in the prime or in a task worktree, is placed for a row an orch sends.
  For any other row it is still refused under the caller rule, before the target hub is read.
  A strand of the prime that is no orch is still refused.
  `newCallerScope` is split so the sandbox check can parse and place the caller with its own role rule.
  The other broker verbs still treat only the exact `orch` role as an orchestrator.
- `pattern/PATTERN-strand-broker.md`, the package docs, the `lym sandbox` help and `docs/overview.md` describe the new admission.

## Design decisions

- **The mark is on the table row.** The verb table is the one closed list of what a sandbox caller may do.
  A row flag keeps both the judge and the broker's early caller check on that list,
  and a later row an orch should send is one flag.
- **On the host, a task-worktree orch keeps its old rights.** An orch in a task worktree has a slug, so it was already a run session on the host for every row.
  The broker refused it outright, and it now admits it for `drift defer` alone.
  This change leaves that difference between host and broker otherwise as it was.
- **Numbered orchs count here alone.** The sandbox admission and `MayDefer` match `orch-N` as an orch.
  The broker's start, list, end and relaunch scopes still treat only the exact `orch` role as an orchestrator,
  so other broker verbs grant no new orchestrator scope.

## Tests

- `TestJudge` gains rows for a prime orch and a numbered prime orch admitted on `drift defer`,
  a prime orch refused on `board upsert`, a prime strand that is no orch refused on `drift defer`,
  and a prime orch refused on a hub the list lacks.
- `TestRunMayWrite` now also drives `MayDefer` over hubs on disk: an orch admitted to defer in a listed sandbox,
  refused for a plain write there, refused on an unlisted hub, and a non-orch prime strand refused.
- `TestDecide` gains broker rows for the same cases through the strand broker,
  including the placed worktree, starter and child argv of an admitted deferral.

## Merge danger

**Door:** two-way
**Blast radius:** sandboxhub
