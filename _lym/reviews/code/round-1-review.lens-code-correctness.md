```yaml
lens: code-correctness
outcome: reported
```

Lens: code-correctness. I ran each function and branch the diff adds or changes on concrete inputs.

**Function and branch list**

- `tenting.readTargets`:
  - A plain directory root holding files is correct: root plus a lexical walk.
  - A missing root is correct: it is kept, with no walk.
  - A root this process cannot list is correct: `SkipDir`, root only.
  - A root that is a symlink to a directory is **not correct**. `os.Stat` sees a directory, but `WalkDir` uses Lstat on the root and does not descend, so nothing beneath is probed one by one.
  - A run from inside a closed area, which cannot list `lym-credentials` but can read `area-token-<k>`, is **not correct**: nothing beneath is probed (finding 1).
- `tenting.readableOf`:
  - "read " lines mixed with write lines are correct: in reads order, prefix-scoped.
  - A duplicate read path is correct: reported once.
  - A file name with a newline is missed. That is accepted, since lym names the credential paths itself.
- `probeScript` read branch:
  - `reads=0` with only guarded paths is correct.
  - Only reads, no guarded: correct, the `find` precheck is skipped by `[ $# -eq "$reads" ]`.
  - A directory is listed with `ls -A`, a file opened with `true <`, and a missing path is skipped: correct.
  - A broken link is skipped: correct.
- `Confinement.Check`:
  - `guarded` nil with reads takes no lock. The read branch changes no mode, so this is correct.
  - The arguments are ordered nonce, count, guarded, reads: correct.
  - A non-zero exit leaves `Readable` empty with an error: correct.
- `checkStart`:
  - A failed credential resolve stops the start: correct.
  - `ErrRefused` keeps its earlier message: correct.
  - A non-empty `Readable` refuses with the refusal: correct.
- `resolveTentCredentials`:
  - An empty dir from `CredentialDir` is an error: correct.
  - A migration error is logged and the run goes on: correct.
  - A `MkdirAll` failure is an error.
  - Inside a tent, `OldPlaceTokenFiles` returns nil: correct.
  - A relative `XDG_CONFIG_HOME` or `GH_CONFIG_DIR` yields relative read paths, which are **not correct** (finding 3).
- `tentCredentials.refusal`:
  - A mix of an old-place file and the credential directory gives both ways forward: correct.
  - gh's `hosts.yml` alone gets the grant way forward, as D4 asks: correct.
- `CredentialDir`:
  - Unset HOME and XDG give `ErrNoCredentialDir`: correct.
  - Inside a tent there is no migration: correct.
  - A migration failure returns the dir and an `ErrCredentialMigration` error: correct.
- `migrateCredentials`:
  - No old files: no lock, nothing created. Correct.
  - A lock failure, as in an unwritable new dir, is an error: correct.
  - A failure partway breaks the loop, leaves the rest in place and releases the lock: correct.
  - An emptied area directory is removed: correct.
- `oldPlaceTokenNames`:
  - A missing dir gives none: correct.
  - An unreadable dir is an error: correct.
  - An `area-token-k` that is a symlink to a directory is **not correct**: `DirEntry.IsDir` is false, so it is skipped (finding 4).
- `migrateTokenFile`:
  - New missing: rename. Old newer: rename over. Equal or older: remove old. All correct.
  - A symlinked old file has the link itself renamed, so the content stays at the link's target: **not correct** (finding 4).
  - Old and new on different filesystems makes the rename fail with EXDEV: **not correct** (finding 2).
- `GHHostsFile`: `GH_CONFIG_DIR`, then XDG, then HOME, each correct on Linux. A relative value is passed through (finding 3).
- `UserConfigSibling`:
  - Absolute XDG, relative XDG, relative HOME and unset each give the right answer: correct.
- `cacheDir`, `writeCachedToken`:
  - `writeCachedToken` runs `MkdirAll` on the new dir: correct.
  - A migration error still gives the dir: correct.
- `NewWithBaseURL` inside a tent:
  - Env set without a trailing slash gets "/" appended: correct.
  - Env unset leaves the default base, and the transport refuses: correct.
- `authRT.RoundTrip` and `sendThroughTentRoute`:
  - Inside a tent with env set: `Authorization` stripped, no token resolved. Correct.
  - Env unset gives `ErrNoTentRoute` before any send: correct.
- `SlackMachine`:
  - The config dir resolves but the credential dir does not, as with relative HOME: error. Correct.
  - A migration error is logged: correct.
- `areacli.lymCredentialDir`, `placesOf`, `installAreaSeams`: the empty-dir and migration-error branches are correct.
- `answerGitCredential` in a tented process inside an area reads the area token and gives the wrong way forward: **not correct** (finding 5).
- Tests, traced:
  - `TestCheckStart_RefusesATentThatCanReadCredentials`:
    - The old-place row fails the lock in a 000 directory, so files stay and are refused: correct.
    - The readable-directory row has the directory made 0700 by the check: correct.
    - The 000-directory row passes: correct.
  - `TestConfinement_CheckProbesReads`: the expected `[openDir, openFile]` matches the trace.
  - `TestCredentialDir_UnreadableOldPlace`: outside a tent, the `ReadDir` fails with EACCES and the result matches `ErrCredentialMigration`. Correct.

**Findings**

1. MEDIUM · design · `internal/tenting/readprobe.go` `readTargets`. The walk beneath a read path runs with the calling lym's own reach. Inside a closed area that lym can read only `lym-credentials/area-token-<k>`, not list `lym-credentials`. The walk then stops at the root, and the area token file is never probed. A session tent there whose policy grants read on the area token directory or file passes all three checks, against D4's "or anything under it". The same skip hits a credential directory that is itself a symlink: `os.Stat` follows it, but `WalkDir` uses Lstat on the root and does not descend.
   - Evidence: `readprobe.go` `readTargets`, the `os.Stat` then `filepath.WalkDir` that returns `fs.SkipDir` on error.
   - Evidence: `areaengine/ruleset.go:54` grants only `geom.TokenDir` among the credential paths.
   - Evidence: `areacli/hub.go:43-44`, where `tokenDir` sits under `credentialDir`.
   - Evidence: `areacli/inside.go:273`, where a revival runs inside the area.
2. LOW · design · `internal/githubclient/credentialdir.go` `migrateTokenFile`, the closing `os.Rename`. Across filesystems, such as `~/.config/lym` symlinked onto another mount, the rename fails with EXDEV on every resolve. Every launch is then refused with the old-place way forward, "deploy the current lym to every hub", which cannot clear it.
   - Evidence: `credentialdir.go` `migrateTokenFile`, which has no copy fallback.
   - Evidence: `tentcredentials.go` `refusal`, the old-place way forward.
3. LOW · design · `internal/githubclient/credentialdir.go` `OldPlaceTokenFiles` and `GHHostsFile`. `OldPlaceTokenFiles` builds paths from `standalonestate.UserConfigDir`, which keeps a relative `XDG_CONFIG_HOME`. `GHHostsFile` takes a relative `GH_CONFIG_DIR` or `XDG_CONFIG_HOME` as given. Both feed `readGuarded`, whose contract says each path is absolute (`tenting.go` `Check` doc). `readTargets` stats against lym's working directory, while the probe shell resolves against `dir` (`cmd.Dir`). A readable old-place token or `hosts.yml` can then be judged missing and not refused.
   - Evidence: `standalonestate.go` `userConfigDirFor`, where the XDG value is taken as given.
   - Evidence: `tenting.go` `runShellCheck`, where `cmd.Dir = dir`.
4. LOW · design · `internal/githubclient/credentialdir.go` `oldPlaceTokenNames` and `migrateTokenFile`, symlinks.
   - An old-place `area-token-<k>` that is a symlink to a directory gives `entry.IsDir()` false. It is neither migrated nor listed for the probe.
   - An old-place `credentials.json` or `slack.json` that is a symlink is renamed as a link. The token content stays at the link's target, possibly still in a tent-readable place, and the next refusal names the new-directory path with the grant way forward.
   - Evidence: the `entry.IsDir() && strings.HasPrefix` case.
   - Evidence: `os.Lstat` then `os.Rename` in `migrateTokenFile`.
5. MEDIUM · design · `internal/areacli/gitcredential.go:75-80`. The area git-credential helper reads the area token with no tent-mark check. Inside a session tent in an area, the start check makes sure the token is unreadable, so `ReadAreaToken` fails. The helper then returns `areaTokenError`, whose way forward tells the operator to write a token into the file. That is wrong there, and D5 says a tented lym reads no token.
   - Evidence: `gitcredential.go`, `lymCredentialDir` then `githubclient.ReadAreaToken`.
   - Evidence: `areatoken.go` `areaTokenError.Error`.

No throwaway repositories created.

Tool calls:
1. Read `cache.go`'s `writeCachedToken` `MkdirAll` and the test helper `setCacheDir`, and grepped for `tentConfinement`. They were needed to trace cache writes into the new directory and the cache-redirection test, which the manifest did not hold. The grep did not match.
