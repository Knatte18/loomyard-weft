```yaml
lens: code-tests
outcome: reported
```

Task: the code-tests lens for this round's diff. For each critical behaviour, I name the test that pins it and flag narrow or redundant tests.

**Per critical behaviour, the test that pins it:**
1. **The node-dist stream holds `bin/node` and npm's package, then `bin/npm` and `bin/npx` as the two launcher scripts, with no path sent twice.** A duplicate path makes farmserve's unpack refuse the toolchain, and the farm would not be provisioned. Pinned by `TestWriteToolchainRoot/ANodeDistributionKeepsNodeAndNpmAloneAndWritesNpmsPrograms`, whose exact entry list is at `internal/farmlisten/provision_test.go:206-287`.
2. **The launcher scripts' exact text: the node path, the npm `-cli.js` path and `"$@"`.** Pinned by the same subtest, which compares content byte for byte (diff lines 285-286).
3. **The written programs travel executable (mode 0755).** A non-executable `bin/npm` fails `npm ci` on the farm. `entriesOf` compares only name, type and content, so the tier0 test does not pin the mode. `TestNodeDistNpmProgramsRunNpmsFilesWithTheNodeBesideThem` pins it: it unpacks the stream with each header's mode and runs the scripts (`internal/farmlisten/node_launch_linux_test.go:177-180, 208`).
4. **The scripts find the node beside them through `${0%/*}` and pass every argument, a spaced one included, with no PATH.** These are shell semantics, which no text comparison checks. Pinned by `TestNodeDistNpmProgramsRunNpmsFilesWithTheNodeBesideThem`, both rows (`node_launch_linux_test.go:171-172`).
5. **The `!isWritten` guard in `writeToolchainRoot`'s keep: a written path replaces a kept entry.** No test reaches it. node-dist's `keptNodeDistEntries` already leaves `bin/npm` and `bin/npx` out, so removing the guard fails nothing. No shipped kind exercises the branch today, so under this lens it is a single untested branch and no finding.
6. **Go, .NET and uv-python kinds write nothing.** No shipped behaviour breaks here, so I raise no finding. `TestWriteToolchainRoot`'s other cases pin their streams unchanged.

**Narrow or redundant tests:**
- `TestNodeDistNpmProgramsRunNpmsFilesWithTheNodeBesideThem` does not duplicate `TestWriteToolchainRoot`. It covers items 3 and 4, which the pinned text cannot. It spawns a shell, so it cannot join the tier0 `TestWriteToolchainRoot`. Its two programs are rows of one table test.
- `unpackToolchainStream` duplicates no helper reachable from this package. farmserve's `unpackFiles` is unexported in another package, and no testkit holds a tar unpack. `entriesOf` reads tar but writes nothing to disk.
- Loosened checks: the removed `{"bin/npm", …, "npm cli"}` and `{"bin/npx", …, "npx cli"}` rows are replaced by the script rows in the same subtest. That changes the expected behaviour as the record asks; it loosens nothing.

**Findings:** none.

**Tool calls:**
1. grep of the farmlisten and farmserve test files for node, their `tiergate.Require` tiers and other `WriteToolchainRoot` callers. My context lacked the package's test inventory, needed to name a broad test the new one could merge into and to see whether a farmserve-side test already unpacks a node stream.

I created no throwaway repositories.
