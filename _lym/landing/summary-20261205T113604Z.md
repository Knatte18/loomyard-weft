# Way forward for old-layout hubs: re-clone, flat profiles, rewritten tags

A hub cloned with the old layout, a `_board` directory beside its pairs and no `_bolt` checkout, had no working way out.
A config load named `lym config reconcile`, which writes nothing that helps.
`lym fabric clone --reset` refused the hub over local archive tags that origin holds under rewritten commits with the same trees.
A fresh clone then kept a `profiles.yaml` whose profiles had the old flat shape, which does not load.
This change fixes all three.

## What changes

- **Old-layout hub refusals name the re-clone.**
  `fabricengine.ConfigDirs` checks a hub that has no Bolt checkout for the old layout's `_board` directory.
  When it finds one, it sets the new `configengine.Dirs.NoBoard`,
  and the refusal over an absent base config file names that reason in place of `lym config reconcile`.
  The text says the hub has the old layout and names `lym fabric clone <records-url> <code-url> --into <parent> --reset`,
  or moving the hub aside and running the same clone.
  `RefuseHubWithoutBolt`, which `lym fabric reconcile` runs, names the old layout as the cause
  instead of a clone that stopped before making its Bolt checkout.
  The reset-clone text is factored out of `RefuseHubWithoutBolt` into `hubReplacementClone`, which both refusals use.
  `lymdirs.OldLayoutBoardDirName` declares the `_board` name.
- **Reset counts a tag that origin holds by name and tree as pushed.**
  `countCommitsOriginLacks` now walks a local tag only when origin has no tag of the same name whose commit has the same tree.
  When the store lacks origin's commit for such a tag, it fetches the tag into `FETCH_HEAD` alone, with `--no-tags`,
  so no local ref moves.
  A tag whose fetch or tree read fails still counts as work.
- **Profiles in the old flat shape are carried to per-recipe blocks.**
  The new one-time reinterpretation `profiles-per-recipe-blocks` (`runprofile.ReinterpretFlatProfiles`) runs first among the profiles module's reinterpretations.
  It finds each profile whose values map module name to keys with no recipe level.
  A flat profile the template names, such as `light` or `docs`, is replaced with the template's profile of that name.
  A flagged line reports each replacement, since the old keys are dropped.
  A flat profile the template does not name, such as `budget`, is flagged with its hand fix and left as it is.
  So is one written through an alias, a merge key or a YAML anchor.

## Design decisions

- The flat profiles are replaced, not converted key by key.
  Their keys, such as `loom.discussion_max_bounces`, were renamed long ago,
  so they cannot be carried over, and nesting them under each recipe would only produce keys no loader reads.
  The replacement drops tuned values, so it is reported as flagged with the `lym config profiles --set` way forward, not as a silent rewrite.
- The config refusal builds its text from the origin URLs alone and reads none of the hub's work.
  `ConfigDirs` runs on every config load, so it runs no `ls-remote` or status scan.
  The clone it names never carries `--discard-work`; if the hub holds work origin lacks,
  that clone's own refusal names the work, and `lym fabric reconcile` names it too.
- `Dirs.NoBoard` is plain text the caller supplies, so `configengine` learns nothing of hub geometry
  and `Dirs` stays comparable.
- The tag rule compares trees only for a tag that origin names under a different commit.
  A tag origin lacks by name still counts, as before.

## Tests

- `TestReinterpretFlatProfiles` (`internal/runprofile`) has rows for a template-named flat profile, which is replaced with its comment and other profiles kept.
  Further rows cover a flat profile the template does not name, an aliased one, a per-recipe profile and the shipped template.
- `TestCommand_HubWithoutItsBoltNamesTheResetClone` (`internal/fabriccli`) gains an `OldLayout` row.
  It checks the `lym fabric reconcile` refusal and a config load through `lym fabric pairs`, which names the clone and the move aside.
  The same row then rewrites two of origin's archive tags, one to a commit with the store's tree and one to an empty tree.
  The reset refusal must count one commit of the records store, the empty-tree tag's.
  The case sits there, not in `internal/fabricengine`, whose tests are at their cap of fixture builder calls.
- The tag-tree fetch passes `--refmap=`, so it writes no remote-tracking ref,
  and it joins the allowlist of fetches that run without the remote-refs lock.
- `TestLookup_ProfilesCarriesTheJacquardBlocksReinterpretationLast` pins the new reinterpretation as the first of the profiles module.

## Merge danger

**Door:** one-way
**Blast radius:** config
