# Arras release refusal names a recipe change that is accepted

Releasing an `arras` entry with no stored decision record is refused, and the refusal names a way forward.
That way forward was to upsert `"recipe":"motif"`,
which is itself refused for a `bug` or `enhancement` entry that has no `motif_reason`.

For such an entry, `checkArrasReleases` now names two routes, and points to `lym board entry-types` for the rule:

- give it recipe `darn`;
- or, for a stated reason, set recipe `motif` together with `motif_reason`.

Every other entry, including a `bug` or `enhancement` that already has a `motif_reason`, gets the `motif` route as before.
The package doc in `internal/boardengine` states the new case.

## Merge danger

**Door:** two-way
**Blast radius:** board
