```yaml
lens: code-affected-set
outcome: reported
```

Task: as the code-affected-set lens, find everything outside the touched lines that the diff's changes force, and report what the diff leaves wrong.

**Per change, the set found and whether it is covered**

1. **New `hubToolchain.writtenPrograms` method** (`internal/farmlisten/language.go:31-33`).
   - Implementers: `goEnvToolchain`, `dotnetSDKToolchain`, `uvPythonToolchain` and `nodeDistToolchain`. All four implement it in the diff.
   - Registry: `hubToolchains` (`language.go:42`) and the test that every declared kind has an entry (`language_test.go:16`). Unaffected.
   - Caller: `writeToolchainRoot` (`provision.go:197`). Covered.
   - No test fake implements the interface.
2. **`keptNodeDistEntries` drops `bin/npm` and `bin/npx`** (`node.go:29`).
   - Readers: `keepsDistributionEntry` (`node.go:96`) and its doc comment (`node.go:93`), updated.
   - Docs: the package doc (`doc.go:37-38`) and the `writeToolchainRoot` doc (`provision.go:183-184`), updated.
   - `docs/languages.md:114`, updated.
   - `internal/langtable/langtable.go:110` ("keeps `node` and npm alone") and `internal/farmserve/doc.go:169` ("npm beside it") are still accurate.
   - The fixture `writeNodeDist` (`node_test.go:49,73-74`) still lays out the links. Its doc is still true, since the tarball has those links.
   - Covered.
3. **Stream shape: two new regular entries of mode 0755 after the tree and the carried files** (`provision.go:220-228`).
   - Readers: the farm's extract `unpackFiles` (`internal/farmserve/unpack.go:30`) takes regular files and creates their parents with `MkdirAll`. `storeToolchain` and `openToEveryUser` keep 0755.
   - The "regular files and directories alone" contract (`internal/farmserve/doc.go:192`, `provision.go:180`) still holds.
   - The pinned test (`provision_test.go:216-217`) is updated.
   - Covered.
4. **Rule documents.**
   - `PATTERN-language-table`: `npm-cli.js` and `npx-cli.js` live in the kind's own code, not in a row's file-name literal.
   - `PATTERN-gate-farm`: only the caller's toolchain travels, and it still does.
   - `PATTERN-test-speed`: the new test opens with `tiergate.Require(t, 1)`, and it spawns a shell, so tier 1 fits.
   - No PATTERN entry or `pattern/` file mentions npm or node-dist.
   - The directive declares no PATTERN changes.
   - Covered.
5. **Commit message**: it has no `Pattern-Departure:`, `Loosened-Check:` or `Root-Cause:` trailer.
   - No departure or loosening needs one. The changed assertions in `provision_test.go` replace the old entries with the new expected stream, which does not widen the test.
   - The record asks for a fix that `Root-Cause:` would cover under the rubric's bug-fix rule. That belongs to the handler's or the scope lens's call, so I'm noting it here only.

**Findings**

None.

**Tool calls**
- Grep for `bin/npm`, `bin/npx`, `keptNodeDistEntries` and the stream-contract wording across Go, md and yaml files: to find the readers and docs of the changed entries, which the manifest lacked.
- Grep of `pattern/`, `PATTERN.md`, `docs/`, farmserve's doc and langtable for npm and node-dist, plus the `hubToolchain` implementers: to check the rule documents and the interface's other implementers.

I created no throwaway repositories.
