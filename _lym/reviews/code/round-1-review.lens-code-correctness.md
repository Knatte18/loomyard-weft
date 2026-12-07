```yaml
lens: code-correctness
outcome: reported
```

Task: correctness lens over the functions and branches this diff adds or changes, running one concrete case through each.

**Cases run**

1. **`npmLauncherScript("npm-cli.js")`** (`internal/farmlisten/node.go:116-120`): correct.
   - It returns `#!/bin/sh\nbin="${0%/*}"\nexec "$bin/node" "$bin/../lib/node_modules/npm/bin/npm-cli.js" "$@"\n`.
   - `path.Join(npmPackageDir, "bin", cliFile)` gives `lib/node_modules/npm/bin/npm-cli.js`. This matches the pinned text at `internal/farmlisten/provision_test.go:285-286`.
2. **The script started by absolute path** (the farm's PATH lookup):
   - `runRequest` puts `filepath.Dir(binary)` first on PATH (`internal/farmserve/runner.go:160`), so a command `npm ci` makes bash exec `&lt;toolchains&gt;/node/v20.11.1/bin/npm`.
   - The kernel hands `/bin/sh` that full path, so `$0` is absolute and `bin` is the distribution's bin. `exec` runs the distribution's node on the real `npm-cli.js`.
   - Node resolves `require('../lib/cli.js')` from that file, `lib/node_modules/npm/lib/cli.js`, which is kept as part of `npmPackageDir`. Correct.
3. **The script started as `./npm`, as `bin/npm` from the root, or with a toolchain path holding spaces:**
   - `$0` is `./npm` or `bin/npm`, so `bin` becomes `.` or `bin`, both of which resolve.
   - Spaces are safe because every expansion is quoted. Correct.
4. **The script started as bare `sh npm` with the working directory inside bin:** wrong result.
   - `$0` is `npm`, which has no `/`, so `${0%/*}` leaves `npm` and the script execs `npm/node`, which does not exist.
   - Nothing in farmserve or the summary starts npm that way: `runRequest` reaches it only through PATH, and the farm stores the distribution by `os.Rename` with no link to it (`internal/farmserve/provision.go` `storeToolchain`). No finding.
5. **Lifecycle scripts and nested `npm`/`node` calls during an install:**
   - npm runs them through `sh -c` with the inherited PATH, plus `node_modules/.bin` directories in front.
   - The toolchain bin is still on that PATH ahead of `distroPath`, so a nested `npm` resolves to the written script by absolute path (case 2), and `node` resolves to the distribution's node. Correct.
6. **`nodeDistToolchain.writtenPrograms()`** (`internal/farmlisten/node.go:110-112`): correct. It returns `bin/npm` and `bin/npx` with the scripts from case 1, using a fresh map on each call.
7. **The three other kinds' `writtenPrograms()`** (`internal/farmlisten/language.go`, diff lines 33-60): correct.
   - Each returns a nil map, so `written[name]` is false and `keep` behaves exactly like `kindKeeps`.
   - `slices.Sorted(maps.Keys(nil))` is empty, so no entry is added. Go, .NET and uv streams are unchanged.
8. **The composed `keep` in `writeToolchainRoot`** (`internal/farmlisten/provision.go:197-203`): correct.
   - `bin/npm` is refused (it is written, and `kindKeeps` already refuses it since `keptNodeDistEntries` dropped it).
   - `bin` is kept because it is a prefix of `bin/node`, and `bin/node` is kept.
   - `lib/node_modules/npm/...` is kept.
   - `LICENSE` and `include/` are refused.
   - The same `keep` passes into `writeEntry` for carried files, so a carried directory is filtered the same way.
9. **The written-programs loop** (`internal/farmlisten/provision.go:220-228`):
   - *Normal case*: it writes headers in sorted order (`bin/npm`, then `bin/npx`) as `TypeReg`, mode 0755, with `Size` equal to the script length. `io.WriteString` writes exactly `Size` bytes, so the tar writer takes no short-write error.
   - *Parent directory*: `bin/` was already sent by the tree because `bin/node` is kept. `unpackFiles`/`writeEntry` also call `MkdirAll` on the parent (`internal/farmserve/unpack.go:91`), so a missing directory entry would not fail either.
   - *Unpack*: `O_EXCL` would refuse a path sent twice. The tree never sends `bin/npm` or `bin/npx` (case 8), and no kind carries files at those paths, so no duplicate arises.
   - *Modes*: unpack applies 0755 minus the umask, and `openToEveryUser` normalises the file to 0755 because the owner may execute it.
   - *`WriteHeader` failure*: the error returns raw, the same as `writeEntry`'s raw `archive.WriteHeader` return.
   - *Write failure*: it is wrapped `farmlisten: send &lt;name&gt;: %w`, the same form as `writeEntry`'s `send &lt;source&gt;`. The caller (`provision.go` around line 170) logs it and closes the connection.
   - Correct.
10. **`writeToolchainRoot` failing on the tree or a carried file before the loop:** it returns before `archive.Close()`, as before this diff. The caller closes the connection, so nothing partial is stored, because farmserve's unpack fails on the truncated stream. Correct, and unchanged.
11. **A carried file whose path is a written program:** the carried loop would send that path, then the written loop would send it again.
    - The Lstat skip at `internal/farmlisten/provision.go:211-214` checks only the root on disk; the written map is not consulted.
    - No kind has both today: node-dist carries nothing, and uv writes nothing. It is latent only, below finding level for correctness.
    - The summary's "no kind can send the same path twice" holds against the tree but not against carried files. That claim is the handler's or the affected-set lens's to weigh.

**Findings:** none at any severity in this lens. Every changed function and branch gives the right result on the cases above, and every error path reports and propagates consistently with its siblings.

**Tool calls:** none. No throwaway repository was created.
