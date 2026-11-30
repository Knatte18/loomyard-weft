# Implementing the clone flow (cards 11 and 12)

Card 11 declares `runClone` as returning `(Snapshot, *Mutations, error)`, which leaves `CloneHub` no way to reach the creating action's token for the seed mark.
It was written to return `(Snapshot, CloneResult, error)` instead, which the report's `renames` cannot express.

Card 11's gate passed although moving the scratch-directory write to a new file broke the uncontained-write guard in `cmd/lym`.
Card 12's gate found it, and its cold fixer answered by changing the write's behaviour;
that was reverted and the allowlist entry moved to the new file.
