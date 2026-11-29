# A recovered stuck batch keeps the first attempt renames in its persisted digest

`recovered-digest-keeps-renames` · Task · bug, webster · running · Code-Burler-Review

## Seen

In `resumed-master-reads-digests`, Code-Review round 1, finding F1 (LOW), accepted by the orch and filed here:
for a batch that went stuck and then recovered, the persisted digest keeps only the recovery report's renames.
A resumed Master's progress lines then omit renames the first attempt made, which record-batch already applied to later cards.
The task landed (`8a6717463`) with `contracts/stencils/webster/webster-template-master.md` saying those lines hold the batch's last recorded attempt;
the persisted digest is unchanged.

## Idea

In `PersistRecoveryTerminal`, before `bs.Digest = digest` (`internal/websterengine/recoverbatch.go`),
prepend to `digest.Renames` each entry of the prior `bs.Digest.Renames` whose `Old` is not already listed.
Add a recoverbatch test row: a stuck digest with one rename recovered done with another, whose persisted digest holds both.
Check first whether the recovery strand is told to re-list earlier renames; `webster-prefix-recovery.md` shows no such rule.
