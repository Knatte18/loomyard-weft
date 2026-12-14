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

## Batch 04-plugin-mirror, attempt 1

`ExtractPluginTar` returns paths relative to its `dir`, and `MirrorFiles` copies only paths under `sourceRel`.
To mirror an unpacked tree, pass `filepath.Dir(dir)` as root, `filepath.Base(dir)` as sourceRel,
and each returned path prefixed with that base. `sourceRel` "" or "." copies nothing.
`ExtractPluginTar` needs `dir` to exist already, and refuses a name that is not `fs.ValidPath`.
`WritePluginTar` takes repository-relative `PluginFile` paths and returns `TreeFile`s relative to the plugin root.
`Holds` expects a verified manifest and treats a missing binary or plugin directory as a mismatch, not an error.
No test drives `ExtractPluginTar`'s refusals (escaping name, escaping symlink, other entry type), since the card names two tests.

Reads:
- `internal/lymrelease/plugintar.go`: PluginFile, WritePluginTar, ExtractPluginTar
- `internal/lymrelease/holds.go`: Machine and Holds
- `internal/lymrelease/installed.go`: InstalledPluginsPath, PluginCacheDir, PluginInstalled
- `internal/lymrelease/mirror.go`: MirrorFiles and copyEntry
- `tools/deploy/main.go` lines 270-335: marketplace parse and syncPlugins, which lists tracked files and mirrors them

## Batch 05-machine-release-verbs, attempt 1

`lym machine release key|trust` live in internal/machinecli/release.go; both carry their result under `release`.
`key` prints the base64 string, `trust` the pin object, and `trust --clear` `{"cleared": true}`.
`key` decides its refusal with `lymrelease.Trusted` (linked and not Own), not `ReadPin`.
The main packages and `cmd/lym` tree checks were not run for the new commands.

Reads:
- `internal/machinecli/cli.go`: deps, productionDeps, newCommand and newReleaseCommand of the machine group
- `internal/machinecli/release.go`: runReleaseKey and runReleaseTrust with the tent refusal
- `internal/lymrelease/pin.go` lines 35-73: ReadPin, WritePin, ClearPin
- `internal/lymrelease/trust.go`: Trust and Trusted

## Batch 06-quarry-probe, attempt 1

An install runs the probe as `lym` + `lymrelease.ProbeGroup` + `lymrelease.ProbeVerb`; it answers `{"ok": true, "commit": "<revision>"}`
and exits non-zero on a failed parse. The commit is empty for a build without a VCS stamp.
quarry gives a Go file at the root of its tree no symbols, so the probe parses `probe/probe.go` inside its temporary directory.
The `cmd/lym` tree checks over the new verb that the card gate skips were not run.

Reads:
- `internal/lymrelease/probe.go`: ProbeGroup, ProbeVerb and ProbeCommitKey
- `internal/quarrycli/probe.go`: newProbeCmd, runProbe and checkProbeParse
- `internal/quarrycli/cli.go` lines 21-80: Command with the pre-run that skips repository resolution for the probe

## Batch 07-release-frames, attempt 1

`lymrelease.Machine` keeps the field names `Lym` and `Lymfarm`; card 8's text calls them LymBinary and FarmBinary.
A receiver sets `Production`, `ProbeBound` (farmwire.UpdateProbeBound) and `Probe`, a closure over `RunProbe` with that bound.
`Decide` returns `DecisionNone|Dev|Refused|Current|Install`; `Install` returns nil for every one but Refused and Install.
`ProbeError.Cause` and `Error()` name no way forward, so the listener adds it; `Install` writes no hub event.
`RunProbe` also wraps `ErrProbeInterrupted` when the caller's ctx ended or the start hit ETXTBSY, so neither records a refusal.
`farmwire.ReleaseOffer` holds `Manifest` and `Signature`, the two fields of `lymrelease.Signed`.
The comment lint refuses a comment line broken mid-phrase.

Reads:
- `internal/farmwire/messages.go`: MaxChunkBytes, UpdateProbeBound, the ReleasePart names, frame types, Hello and the release messages
- `internal/lymrelease/decide.go`: Decision constants, Verdict and Decide
- `internal/lymrelease/install.go` lines 18-75: Parts, ProbeError, ErrProbeInterrupted and Install
- `internal/lymrelease/holds.go` lines 11-55: Machine and Holds
- `internal/lymrelease/runprobe.go`: RunProbe
- `internal/lymrelease/release.go`: NextSerial, ReadRelease, ReleaseSerial, WriteRelease
- `internal/lymrelease/manifest.go`: PluginRef, Manifest, Signed, ThisPlatform, Sign, Verify

## Batch 09-listener-release, attempt 1

farmlisten.Options gained BinarySHA256, Release (*lymrelease.Machine), RecordEvent and ReleaseFetchBound; Run ignores offers while Release is nil.
The caller that builds Options in internal/gatecli/farm.go sets none of them yet.
ReplaceListenerVerb is declared in farmlisten and nothing uses it yet.
A listener takes one offer at a time and drops another meanwhile, during the decision as well as the fetch and install.
Install runs under context.Background(), since offer receives no context to detach from.
greetAs in update_test.go now takes a whole farmwire.Hello.
The packages that import farmlisten were built, but the main packages and the cmd/lym tree checks the card gate skips were not run.

Reads:
- `internal/farmlisten/release.go`: offer, receiveChunk, the release spool, the install wait, and the dev and refused causes
- `internal/farmlisten/run.go` lines 25-95: ReplaceListenerVerb and Options with the release fields
- `internal/farmlisten/state.go` lines 44-215: State.BinarySHA256, DownReason and Farm with ReleaseSerials and ReleaseDown
- `internal/farmlisten/release_test.go` lines 30-160: newReceiver, releaseOf, offerOf, listenForReleases and the farm-end helpers
- `internal/gatecli/farm.go` lines 190-240: where the listen verb builds farmlisten.Options and calls Run

## Batch 10-replacing-start, attempt 1

`lym gate farm replace-listener` exists and prints `listener`: nothing, start, end-and-start or leave.
An unpaired hub (no listen address) counts as farm off, so it prints nothing.
`replaceFarmListener` takes no start lock of its own, since `startFarmListener` takes it.
It repeats that function's address, token and forward match, so a change to one needs the other.
A refused release is recorded with the actor `<shortname>:FARM`.
TestFarmListenerLifeCycle is skipped by the card gate; it passed when run alone at tier 1.

Reads:
- `internal/gatecli/farm.go`: farmCmd, the replace-listener verb, replaceFarmListener, runFarmListen with its release options
- `internal/gatecli/pair.go` lines 513-583: startFarmListener
- `internal/farmcore/listener.go`: ReplaceFacts and ReplaceListener beside the other listener decisions
- `internal/farmlisten/run.go` lines 25-85: ReplaceListenerVerb and Options

## Batch 12-signed-deploy, attempt 1

A production deploy on a key-holding machine now signs a release (tools/deploy/release.go) and runs
`gate farm replace-listener` in the prime of each farm-on hub. Farm on means gate.farm.enabled.
Tests cover signRelease and startListeners only; writeRelease and readHubFarms are untested, and no signed deploy has been run.
readHubFarm names the prime from the hub directory name less its hub suffix, as internal/strandbroker does, with no git call.
The card gate's cold fixer re-wrapped comment lines: the comment lint refuses a line broken mid-phrase.

Reads:
- `tools/deploy/release.go`: releasePlugin, hubFarm, readHubFarms, signRelease, writeRelease and startListeners
- `tools/deploy/main.go` lines 25-160: run with the signing steps, and programs
- `internal/lymrelease/release.go`: NextSerial, ReadRelease, ReleaseSerial and WriteRelease
- `internal/farmlisten/state.go` lines 44-256: State, Farm.ReleaseSerials, Held and ReadState
- `docs/overview.md` lines 1284-1294: the replace-listener bullet with the release route
