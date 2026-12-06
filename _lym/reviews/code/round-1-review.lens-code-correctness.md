```yaml
lens: code-correctness
outcome: reported
```

Lens: code-correctness. I traced each function and branch the diff adds or changes, one concrete input at a time, against the base code.

**Per function and branch: the case I ran, and the result**

- **`configreg.SettingsMover.Move`, empty or whitespace document:** `objectAt` returns nil with `probed` set, so every move is skipped and the document comes back unchanged with no lines. That matches the base: `parseMappingRoot` gives a nil root and `MoveKeys` returns the document unchanged. Correct.
- **`Move`, unparseable document:** `objectAt` returns `probed=false`, so nothing is skipped. `AreaLeafMoves` fails and the error reads "expand the cross-module moves", the same as the base. Correct.
- **`Move`, top-level scalar or sequence:** `objectAt` returns nil with `probed=false`. `AreaLeafMoves` fails through `parseMappingRoot` with "top level is a …", the same as the base. Correct.
- **`Move`, prefix missing or not a mapping, including an alias on the prefix path:** `objectAt` returns nil with `probed` set, so all moves are skipped. The base did the same: `MoveKeys` and `AreaLeafMoves` give no change when the prefix holds no mapping. Correct.
- **`Move`, prefix key holding a dot (`{"p.x", "r"}`):** `childAt` matches the key whole, as `mappingIndex` does in `MoveKeys`, so the probe and the move agree. Correct.
- **`Move`, cross-module step then own-move step** (row `{loom: {discussion: opus, discussion_max_bounces: 2}}`): the cross table moves `loom.discussion_max_bounces` into `motif`. Re-probing after that step sees `motif.discussion_max_bounces`, so `motif`'s own move still runs and the output matches the three expected lines. Correct.
- **`Move`, cross table empty:** the base called `MoveKeys` with an empty table and got the document back unchanged, so skipping that call is equivalent. Correct.
- **`Move`, own moves not re-probed between modules:** each module's `MoveKeys` runs under `prefix + module` with new paths relative to that module, so one module's move cannot add an old key to another module's object. The single probe is sound. Correct.
- **`crossMoveTable`, area set to null (`tapestry: null`):** `valueAt` returns the non-nil null scalar, so the area is expanded and `AreaLeafMoves` maps it to the new area, as in the base. An area under a null module (`loom:` with area `loom.discussion`) returns nil and is skipped; the base's `findValueNode` also gave nil, so its table was empty. Correct.
- **`holdsOldKey` and `valueAt`:** an old key nested as `a.b` is split on dots, as `splitLastSegment` and `findValueNode` do. A module object that is an alias or a merge key is followed by neither the new code nor the base. Correct.
- **`objectAt`, comment-only document:** it returns nil with `probed` set, and the base's `documentRoot` was nil, so both leave the document unchanged. Correct.
- **`decideHubBaseFile`, early return (non-hub-wide module, file absent, `seedDefaults` off):** same condition and result as the base; no file and no template base is written. Correct.
- **`decideHubBaseFile`, seed choice for an absent file with `in.prime` nil or set:** the condition matches the base. The prime bytes went through `primeConfig` in the shell, so they are already filtered. Correct.
- **Seed-only, absent file with no prime:** the template is written verbatim and `changed=true`, as in the base. Correct.
- **Seed-only, present file, template base present and failing to move:** `break` leaves the switch and a `*FileError` naming the template base is returned, the same as the base. Correct.
- **`!in.present` with a prime seed whose `moveOldKeys` fails:** the error path is re-aimed at the prime's copy, as in the base. When `sparseSeed` fails, the error is wrapped by `primeSeedError`. Correct.
- **Default branch, `pruneUnknown` on and off:** same calls and same `changed` rule as the base. Correct.
- **Output:** a changed non-seed-only file that is left blank gets the header, as the base did under Apply. Since only `outcome.file` is written, `Applied` is unchanged. The template-base rule is the base's rule with the Apply check moved to the shell. Correct.
- **`moveSettingsBlocks`, one mover shared by the template base and the file:** the mover keeps no state between calls, and its block iteration and line format are unchanged. Correct.
- **`readHubBaseFile`, `pending` holding nil for a path:** `fs.ErrNotExist` satisfies `os.IsNotExist`, so the file reads as absent, as in the base. Any other read error becomes a `*FileError`, as in the base. Correct.
- **`readHubBaseFile`, seed-only non-hub-wide module, file absent, `SeedDefaults` off, template base unreadable:** the result differs from the base. See finding 1.
- **`ReconcileHubWideAt` shell, dry run:** nothing is written and `Applied`/`WroteTemplateBase` stay false. On Apply it writes exactly `outcome.file` and `outcome.templateBase`. Correct.

**Findings**

1. **LOW, design.** Location: `internal/configsync/configsync.go`, `readHubBaseFile`.
   - The template base is read before the early-return rule, so a read failure now fails the run in a case where the base never read the file. The case is a seed-only, non-hub-wide module, such as `models`, with its board file absent and `SeedDefaults` off.
   - Before, an unreadable `models.template-base` beside an absent `models.yaml` gave a no-op result; now both the dry run and the apply return a `*FileError`.
   - Evidence: in the old loop (diff piece 004), the early `continue` for `!m.HubWide && fileAbsent && !opts.SeedDefaults` came before `readTemplateBase`. The new `readHubBaseFile` (piece 004, end) calls `readTemplateBase` whenever `m.SeedOnly`, and `decideHubBaseFile` returns early only afterwards (`hubbase.go:49-51`).
   - The change description declares this as intended. As a correctness matter, the I/O split widened an error path that the decision itself never consults.
   - Fix: in `readHubBaseFile`, skip `readTemplateBase` when `!m.HubWide && absent && !seedDefaults`, passing `seedDefaults` in. This keeps the base's behaviour.

I found no other wrong result, swallowed error or inconsistent state on a failure path.

**Tool calls**

1. Read `yamlengine.parseMappingRoot` and `configreg.moveLines`: needed to compare `Move` with the base for empty, non-mapping and unparseable roots, and for an empty change list. My context showed neither definition.

I created no throwaway repository.
