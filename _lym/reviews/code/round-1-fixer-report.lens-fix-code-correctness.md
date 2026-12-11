```yaml
lens: fix-code-correctness
outcome: reported
```

fix-code-correctness: I checked whether the fixer's changed code runs right on concrete inputs and whether its callers and added tests still hold.

**MEDIUM — the refusal for a linked old-place token file names a way forward that cannot clear it**
- Changed text: `migrateTokenFile` in `internal/githubclient/credentialdir.go`, the new `!oldInfo.Mode().IsRegular()` branch, together with the F7 rule that keeps that path on the probe list.
- Case: `~/.config/lym/credentials.json` is a link to a readable file.
  1. Every `CredentialDir` call returns `ErrCredentialMigration`, and `resolveTentCredentials` only logs it.
  2. `OldPlaceTokenFiles` lists the link, and the probe's `true <"$p"` follows it, so the path comes back readable.
  3. `tentCredentials.refusal` puts the path in the old-place group, whose way forward reads "deploy the current lym to every hub of the machine and start again".
- Deploying the current lym does not clear it: the current lym refuses to move a link, so every launch, code run and revival is refused with that advice.
- The advice that does clear it ("replace it with the file it stands for") is only in the logged migration error, never in the refusal.
- This is a step that cannot be carried out.

**LOW — an old-place link named `area-token-*` whose target can't be read now refuses every start**
- Changed text: `oldPlaceTokenNames`, the new `entry.Type()&fs.ModeSymlink != 0` case.
- Case: such a link points at a directory with mode 0o000.
  1. `os.Lstat(oldDir/area-token-x/token)` follows the directory link and fails with EACCES, which is neither ErrNotExist nor ENOTDIR.
  2. `oldPlaceTokenNames` returns that error, so `OldPlaceTokenFiles` fails.
  3. `resolveTentCredentials` then refuses every start with "make that directory readable for this user", but the config directory is already readable; the link's target is the blocker.
- Before the fix such a link was skipped. The fix newly makes this reachable.

**Checked and holding** (no finding):
- `readTargets` maps paths back under the link as intended. For root `/b/link` resolving to `/b/open`, the walk's `/b/open/token` becomes `filepath.Join("/b/link", "/token")`, which is `/b/link/token`. A root whose target can't be listed is still skipped after the root itself.
- `absoluteCredentialPath`: the old-place and gh hosts paths are stored absolute, so `refusal`'s `slices.Contains` matches the absolute names the probe prints.
- `paths()` adds the area token entries only when `AreaTokenFile` is set. If the credential directory could be listed, a path would appear twice, but `readableOf` reports it once.
- `migrateCredentials`: `errors.Join` of an all-nil list is nil. A listing error yields no names and is reported.
- `os.Rename`'s `*LinkError` unwraps to `syscall.EXDEV`, so `errors.Is` sees it.
- `copyTokenFile`: if removing the old file fails, the next resolve sees the copy is newer and removes the old file.
- On Windows the EXDEV fallback never fires, but there the credential directory lies inside the old place, so both sit on one volume.
- `CredentialDir` callers stay correct:
  - `SlackMachine` and `placesOf` resolve the config directory first, so the hubgeom tests' refusal text naming HOME, XDG_CONFIG_HOME and LOCALAPPDATA still holds.
  - Inside an area, `LYM_STATE_HOME` carries the host's state base, so the token directory resolves to the same path inside and out.
- The `InstallAreaToken` call in the shuttleengine test runs in a non-parallel top-level test, so no parallel test overlaps it.
- Every test the fix added or moved was seen failing with its defect put back: the probe link row, the area token row, the F2 location tests, `TestCredentialDir_LinkedOldPlaceTokens` and the TestArea tent row. Each of the two F7 breaks hits its own assertion, lines 174/175 and 177/180.
- F6 and F8 have no test, which the rubric does not count as a finding.

Further tool calls: none.
Throwaway repositories created: none.
