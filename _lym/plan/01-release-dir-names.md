# Card 1 — release-dir-names

**Create:**
- `plan:internal/lymdirs#ReleaseDirName` -> `const ReleaseDirName = "lym-release"`
- `plan:internal/lymdirs#ReleaseManifestFileName` -> `const ReleaseManifestFileName = "manifest.json"`
- `plan:internal/lymdirs#ReleaseSignatureFileName` -> `const ReleaseSignatureFileName = "manifest.sig"`
- `plan:internal/lymdirs#ReleasePluginTarFileName` -> `const ReleasePluginTarFileName = "plugin.tar"`
- `plan:internal/lymdirs#ReleaseInstallLockName` -> `const ReleaseInstallLockName = "install.lock"`
- `plan:internal/lymdirs#ReleasePinDirName` -> `const ReleasePinDirName = "lym-release-pin"`
- `plan:internal/lymdirs#ReleasePinFileName` -> `const ReleasePinFileName = "pin.json"`
- `plan:internal/lymdirs#ReleaseRefusedFileName` -> `const ReleaseRefusedFileName = "refused.json"`
- `plan:internal/lymdirs#ReleaseKeyFileName` -> `const ReleaseKeyFileName = "release-key"`

**Edit:**
- `pattern/PATTERN-lym-files.md`

**Uses:**
- `internal/lymdirs/doc.go`
- `internal/lymdirs#CredentialDirName`

**Intent:** Name every file and directory of the release route in `internal/lymdirs/dirs.go`, per `PATTERN-lym-files` (D1, D3, D6).
Each constant gets a doc comment in the style of `GitShimDirName`'s, stating where it sits and who writes it:

- `ReleaseDirName` is the release directory under the per-user lym state directory (`standalonestate.UserStateDir`).
  It holds one release: the manifest, its signature and the plugin tar, each named by the three file constants below, and the install lock beside them.
  A signed production deploy writes it on the signing machine, and a listener's install writes it on a receiving machine.
- `ReleaseInstallLockName` is the machine-wide lock in the release directory that an install holds, so two hubs' listeners on one machine install once.
- `ReleasePinDirName` is the pin directory under the per-user lym state directory, beside the release directory.
  It holds the pin file `ReleasePinFileName`, which names the trusted machine and its public key,
  and the refused-serial record `ReleaseRefusedFileName`, each with its lock beside it.
- `ReleaseKeyFileName` is the machine's ed25519 release private key in the credential directory `CredentialDirName`, which no tent may read.

`pattern/PATTERN-lym-files.md`'s Machine-wide state section, which lists each directory under the per-user state directory by its `lymdirs` name, gains a bullet for the release directory and one for the pin directory,
each saying what it holds, that a confined session does not write it, and that the pin is a receiving machine's whole trust root;
the credential directory's mention names the release key file beside the token files.

The names hold no behaviour of their own, so this card carries no test; card 2 onwards reads them.
`internal/lymdirs/doc.go` documents the package, not each name, and stays as it is.

**ImpactSummary:** Adds names and background bullets only; no code reads the names until card 2.
