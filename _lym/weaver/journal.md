## Batch 01-release-dir-names, attempt 1

The static link flags apply to the production lym on every OS, as card 11 asks. The macOS linker has no `-static`,
so a production deploy there would likely fail to link; this is untried, and the parent decides whether it matters.
D2's container check is still to be run by the operator: the command and image are in the doc comment of
`TestBuildCommand_ProductionLymLinksStatically` in tools/deploy/main_test.go.
The comment lint rejects a comment line broken mid-phrase, so write one short sentence per line.

Reads:
- `internal/lymdirs/dirs.go` lines 26-76: the credential directory names and the release, pin and key file names
- `tools/deploy/main.go` lines 52-205: run, buildProgram, programs(dev), buildCommand, installPrograms and installBinary
- `tools/deploy/main.go` lines 272-392: marketplace parse, syncPlugins, mirrorFiles and copyEntry, the plugin mirror

## Batch 02-release-manifest, attempt 1

`internal/lymrelease` exports `ModeRegular`, `ModeExecutable` and `ModeSymlink`; map git modes onto them.
`ReadRelease` returns unverified bytes, so call `Verify` on them.
`Verify` panics on a trusted key that is not `ed25519.PublicKeySize` long, so whatever reads the pin must check the length.
`DiskTree` returns an error for a missing directory and for a file that is neither regular nor a symlink.
On Windows no file has an execute bit, so `DiskTree` there never yields `100755`.
A plugin holding an executable file would then not match a Windows receiver's tree; this is untried.

Reads:
- `internal/lymrelease/manifest.go`: PluginRef, Manifest, Signed, ThisPlatform, Sign, Verify
- `internal/lymrelease/tree.go`: git mode constants, TreeFile, TreeHash, DiskTree, FileSHA256
- `internal/lymrelease/release.go`: NextSerial, ReadRelease, ReleaseSerial, WriteRelease
- `internal/lymrelease/dirs.go`: Dirs, UserDirs, ReleaseDir, PinDir
- `internal/fsx/fsx.go` lines 48-76: AtomicWriteBytes

## Batch 03-release-keys, attempt 1

`Trusted` returns Trust{Key, Own} and not the pinned machine's name; `ReadPin` gives the name.
`ReadPin` already refuses a pinned key of the wrong length, so `Trust.Key` is safe to pass to `Verify`.
`WritePin` does not check the key's length, so a caller taking a typed key parses it with `ParseKey` first.
The key, pin and refused-record errors name no way forward; a CLI verb that shows them adds its own.
The tent refusal for the key and trust verbs (D3) is not in `lymrelease`; the verbs have to add it.

Reads:
- `internal/lymrelease/key.go`: EncodeKey, ParseKey, EnsureKey, PrivateKey
- `internal/lymrelease/pin.go`: Pin, Refusal, ReadPin, WritePin, ClearPin, ReadRefused, RecordRefused
- `internal/lymrelease/trust.go`: Trust, Trusted
- `internal/lymrelease/dirs.go`: Dirs, UserDirs, ReleaseDir, PinDir
