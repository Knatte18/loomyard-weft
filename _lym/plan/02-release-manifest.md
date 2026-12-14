# Card 2 — release-manifest

**Create:**
- `internal/lymrelease/doc.go`
- `plan:internal/lymrelease#Dirs` -> `type Dirs struct`
- `plan:internal/lymrelease#UserDirs` -> `func UserDirs() (Dirs, error)`
- `plan:internal/lymrelease#Dirs.ReleaseDir` -> `func (d Dirs) ReleaseDir() string`
- `plan:internal/lymrelease#Dirs.PinDir` -> `func (d Dirs) PinDir() string`
- `plan:internal/lymrelease#PluginRef` -> `type PluginRef struct`
- `plan:internal/lymrelease#Manifest` -> `type Manifest struct`
- `plan:internal/lymrelease#Signed` -> `type Signed struct`
- `plan:internal/lymrelease#ThisPlatform` -> `func ThisPlatform() string`
- `plan:internal/lymrelease#Sign` -> `func Sign(manifest Manifest, key ed25519.PrivateKey) (Signed, error)`
- `plan:internal/lymrelease#Verify` -> `func Verify(signed Signed, trusted ed25519.PublicKey, platform string) (Manifest, error)`
- `plan:internal/lymrelease#TreeFile` -> `type TreeFile struct`
- `plan:internal/lymrelease#TreeHash` -> `func TreeHash(files []TreeFile) string`
- `plan:internal/lymrelease#DiskTree` -> `func DiskTree(dir string) ([]TreeFile, error)`
- `plan:internal/lymrelease#FileSHA256` -> `func FileSHA256(path string) (string, error)`
- `plan:internal/lymrelease#NextSerial` -> `func NextSerial(now time.Time, floor uint64) uint64`
- `plan:internal/lymrelease#ReadRelease` -> `func ReadRelease(dir string) (Signed, bool, error)`
- `plan:internal/lymrelease#WriteRelease` -> `func WriteRelease(dir string, signed Signed, pluginTar io.Reader) error`
- `plan:internal/lymrelease#ReleaseSerial` -> `func ReleaseSerial(dir string) (uint64, bool, error)`
- `plan:internal/lymrelease#TestWriteRelease` -> `func TestWriteRelease(t *testing.T)`
- `plan:internal/lymrelease#TestSignAndVerify` -> `func TestSignAndVerify(t *testing.T)`
- `plan:internal/lymrelease#TestTreeHash` -> `func TestTreeHash(t *testing.T)`
- `plan:internal/lymrelease#TestNextSerial` -> `func TestNextSerial(t *testing.T)`
- `internal/lymrelease/testmain_test.go`

**Extends:**
- `docs/overview.md`

**Uses:**
- `internal/lymdirs#ReleaseDirName`
- `internal/lymdirs#ReleaseManifestFileName`
- `internal/lymdirs#ReleaseSignatureFileName`
- `internal/lymdirs#ReleasePluginTarFileName`
- `internal/lymdirs#ReleasePinDirName`
- `internal/lymdirs#CredentialDirName`
- `internal/standalonestate#UserStateDir`

**Intent:** Start `internal/lymrelease` (new) with the manifest, its ed25519 signature, the plugin tree hash, the serial and the release directory's reader and writer (D1).
Signing uses Go's standard `crypto/ed25519`; the package imports no `internal/farmwire`, so `TestFarmRunRoute`'s route list stays as it is (`PATTERN-gate-farm`).

- `Dirs` holds the two roots the package works under: `State`, the per-user lym state directory, and `Credential`, the credential directory under it.
  `UserDirs` resolves them from `standalonestate.UserStateDir` and `lymdirs.CredentialDirName`; tests build a `Dirs` over `t.TempDir()`.
  `ReleaseDir` and `PinDir` join `State` with `lymdirs.ReleaseDirName` and `lymdirs.ReleasePinDirName`.
- `Manifest` names the commit, the serial (`uint64`), the platform as `ThisPlatform` renders it (`GOOS/GOARCH`),
  the plugin as a `PluginRef` (marketplace, name, version), the SHA-256 in hex of `lym` and of `lymfarm`, and the plugin tree hash.
- `Sign` marshals the manifest to JSON and signs those bytes; `Signed` carries the bytes and the signature, so a carrier passes them on unchanged.
- `Verify` refuses, each with its cause: a signature that does not verify against `trusted`, as a changed hash or another key gives;
  a manifest that does not decode; and a platform other than `platform`.
  It returns the decoded manifest on a pass.
- `TreeFile` is one tracked file of the plugin: its slash path relative to the plugin root, its git mode (`100644`, `100755` or `120000`, named constants) and its content's SHA-256.
  A symlink's content is its link text, as `os.Readlink` returns it and as git stores a `120000` blob, never the bytes of the file it points to,
  so a link to a directory hashes too.
  `TreeHash` sorts the files by path and returns the SHA-256 of the listing of one `<mode> <sha256> <path>` line per file; no permission bit, mtime, uid or gid enters it.
  `DiskTree` builds the listing over a plugin cache version directory, mapping a symlink to `120000`, a regular file with the owner's execute bit to `100755` and any other regular file to `100644`.
- `FileSHA256` returns a file's SHA-256 in hex, for the manifest's binary hashes and the verified-release check.
- `NextSerial` returns the larger of `now`'s UTC Unix nanoseconds and `floor + 1`.
  The caller passes as floor the serial `ReleaseSerial` reads, or, when the directory has none, the highest serial a farm's Hello names (card 12), so a clock set back still yields a higher serial.
- `ReadRelease` reads the manifest and the signature from a release directory and reports false with no error when either is missing.
  `ReleaseSerial` returns the serial the directory's manifest names, with or without a signature, and reports false with no error when there is no manifest.
  `WriteRelease` first removes the directory's signature, then writes the manifest, the plugin tar and the signature in that order, each through a temporary file renamed into place.
  A death part way therefore leaves no signature, so a reader never takes a tar of another release than the manifest names,
  and the manifest still holds a serial floor no lower than the release it replaced.

`internal/lymrelease/doc.go` opens the package doc: what a release is, the manifest's fields, how the tree hash ignores on-disk modes, and the serial rule.
Later cards add to it.
`docs/overview.md`'s package tree gains a line for `internal/lymrelease`.
`internal/lymrelease/testmain_test.go`, untagged, holds the package's `TestMain`, which runs its tests through `tmuxkit.Main`, shaped like `internal/farmcore/testmain_test.go` (`PATTERN-test-isolation`).

`TestSignAndVerify`, tier0, signs one manifest with a key made by `ed25519.GenerateKey` over a seeded reader and verifies it; its rows refuse a manifest whose `lym` hash was changed after signing, a signature checked against another key, and another platform, each with exact equality on the decoded manifest where it passes.
`TestTreeHash`, tier0, holds that `TreeHash` of a hand-written listing of three files (`100644` a, `100755` bin/x, `120000` l) equals a literal hex digest the test spells out,
worked out once from that listing's text, so a hash that drops the mode, the path or the content fails;
and that `DiskTree` over a directory holding those files, written with modes 0644 and 0755 and the symlink `l`, gives that same literal digest,
where `l`'s target is a file whose bytes differ from its link text, so a `DiskTree` that follows the link fails.
The umask row lives in card 4's `TestHolds`, where the acceptance criterion places it.
`TestNextSerial`, tier0, holds that a `now` earlier than the floor still yields `floor + 1`, and a later one yields its own nanoseconds.
`TestWriteRelease`, tier0, over `t.TempDir()`, writes a release, then writes a higher serial with a tar reader that fails,
and asserts that `ReadRelease` reports no release and `ReleaseSerial` returns the higher serial.
The four add about one second to a tier0 run.

**ImpactSummary:** A new package and one line in the overview's package tree; no existing code reads the package yet.
