# Resumed webster Master gets recorded batches' digest lists in its prompt

A webster Master resumed after an earlier session recorded every batch `done` forks nothing, so it reads no digest.
Its summary contract asks for each batch's deviations and departures from the digests.
The progress section carried only each batch's status and pattern departures,
so such a run's summary reported the rest as unknown although the run state held it.

Closes #303

## What changes

- `RenderProgress` in `internal/websterengine/render.go` puts three indented lines under each terminal batch that has a recorded digest, unless the batch is `failed`:
  `scope guard deviations`, `pattern departures` and `renames`, each `none` for an empty list.
  A rename renders as `old -> new (reason)`, with line breaks in its fields collapsed to spaces.
  The inline `(pattern departures: …)` suffix is replaced by the departures line.
- `contracts/stencils/webster/webster-template-master.md` explains the indented lines and counts them as implementer output the Master sees.
  The summary contract now asks for renames too.
  A batch this session recorded takes its lists from the digest the Master read,
  and a batch an earlier session recorded takes them from its progress lines, when it has them.

## Design decisions

- The lists are rendered into the prompt rather than printed by a new `lym webster` verb or written into the summary by Go.
  The progress section already reads each batch's persisted record, and the Master stays the summary's writer.
- A `failed` batch keeps its bare status line: its digest records none of these lists,
  so `none` would claim a result that was never computed.
  `stuck` and `dead` batches keep their lines.
- An empty list reads `none` instead of being dropped, since for deviations that is the scope guard result the summary reports.

## To check by hand

- LOW, `PersistRecoveryTerminal` in `internal/websterengine/recoverbatch.go`:
  a batch that went stuck and then recovered persists only the recovery digest,
  so a resumed Master's progress lines can omit renames the first attempt made and that were already applied to later cards.
  The stencil now says the lines hold the batch's last recorded attempt;
  the persisted digest itself is unchanged.
  Check that this limit is acceptable.

## Merge danger

**Door:** two-way
**Blast radius:** webster
