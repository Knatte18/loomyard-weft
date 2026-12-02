```yaml
lens: fix-proposal
outcome: reported
```

The proposals hold except one: the F3 proposal, which the fixer carried out, breaks D5 for writes to `profiles.yaml`.

**MEDIUM: an in-memory move inside the profiles check lets an old name be written to `profiles.yaml`.**
- **Changed text:** D4, "Every read of a settings block moves old names in memory with `configreg.MoveRunSettings` before it checks them … The reads are the profiles check, `checkProfiles` … which is the profiles module's `CheckLoad`". This is also the configreg acceptance bullet "the profiles check passes a profile holding it".
- **Case:** the F3 proposal counts `checkProfiles` as a read path, but it is also the profiles module's write check:
  - `internal/configreg/configreg.go:174` sets `CheckLoad: checkProfiles`.
  - `internal/configcli/configcli.go:298-303` and `365-372` run `module.CheckLoad` before and after a `lym config <module>` set.
  - `internal/configcli/hubwide.go:388` runs `module.CheckLoad` to validate a hub-wide file before committing it.
- **Result:** once `checkProfiles` moves old names before `PrepareRunSettings`, a write such as `lym config profiles` setting `<profile>.<recipe>.tapestry.implementer` passes validation and is committed under the old name.
- **Contradiction:** D5 says "Every place a person or agent writes a key refuses an old name and names the new full key name". A profiles write is now a write that accepts it. The old-name value then stays in `profiles.yaml` until the next walk's block move.
- **Fix direction:** keep the in-memory move out of `CheckLoad`. Either the profiles read for a run's seed moves the names, or configcli's write check refuses an old cross-module name before it runs `CheckLoad`. D4 or D5 should say which.

Tool calls beyond my context:
1. A grep of `internal/loomengine` for `OpenMaps`, to check whether moving `tapestry` leaf by leaf could split per-name map entries. It cannot: its open maps are per-round lists, which are single leaves. My context did not show tapestry's spec.
2. A grep of `internal` for `checkProfiles` and `CheckLoad(` callers, to learn whether the "read path" the proposal named is also a write check. My context showed only `checkProfiles` itself.

I created no throwaway repositories.
