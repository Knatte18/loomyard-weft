```yaml
lens: code-correctness
outcome: reported
```

Task: correctness lens over every function, branch and error path the diff adds or changes.

**Per function or branch, the case I ran and the verdict**

- `readLockedTarballs`, lock absent: the "holds no readable" cause. Correct.
- `readLockedTarballs`, JSON that doesn't parse: the parse cause. Correct.
- `readLockedTarballs`, `lockfileVersion` missing (0) or 1: the version cause with a way forward. Correct.
- `lockedTarballs` key selection:
  - `""` and `packages/halve` are skipped.
  - `node_modules/halve` is skipped through `link`.
  - `node_modules/@s/a` gives `@s/a`, and `packages/halve/node_modules/lodash` gives `lodash`.
  - `node_modules/` with an empty tail is skipped.
  - Correct.
- `lockedTarballs` order: the platform skip runs before the URL and integrity checks, so a foreign entry with a git source raises no cause. Correct.
- `lockedTarballs`, `resolved` set to `""`, `git+ssh:` or `https://` with no host: a local cause. Correct, though for `""` the cause quotes an empty source.
- `lockedTarballs`, the same name, version and digest under two keys: deduplicated. Sorted by name, version and digest. Correct.
- `sha512Hex`:
  - a `sha1-` value, a mixed `sha1 sha512` value, and an `?opt` suffix all decode correctly;
  - a short base64 value is rejected.
  - Correct.
- `npmPlatformList.allows` against npm-install-checks' `checkList`:
  - empty list admits;
  - `["any"]` admits;
  - `["!win32"]` against `linux` admits;
  - `["!linux"]` rejects;
  - `["x64","arm64"]` against `arm64` admits.
  - Correct.
- `npmPlatformList.UnmarshalJSON`, input `null`: wrong (finding 2).
- `hubNodeArch`: correct for amd64, arm64, 386 and arm. Wrong for ppc64le, mipsle and mips64le (finding 3).
- `archive`:
  - empty `FetchRoot` returns an error;
  - a dep the lock no longer names returns an error;
  - a bad version returns an error;
  - a target already present is not fetched again;
  - when a fetch fails partway, the earlier verified files stay and the error is returned.
  - Correct.
- `fetchFile`:
  - a nil client falls back to `http.DefaultClient`;
  - a non-200 answer wraps `*fetchStatusError`;
  - a transport error is wrapped with the URL.
  - Correct.
- `fetchTarball`, a 403 answer: caught by `errors.As` and reported with the host and the key. The gate caller turns it into a local fallback (`farmattempt.go:529-530`). Correct.
- `writeWhole`, digest mismatch: the temp file is removed and the target is never written. Correct on state, but the error is misreported (finding 1).
- `writeWhole`, zero `fileDigest` (the uv marker): no check. Correct.
- `writeWhole`, copy or close failure: joined and the temp file removed. Correct.
- uv refactor:
  - `fetchWheel` error and status text match the old wording;
  - `holdWheels` passes the client through;
  - the only change in behaviour is that a `sha256:` hash with nothing after it now fails the check, where it used to skip it. That is stricter, not a defect.
  - Correct.
- `NPMContentFile`:
  - uppercase digest, 64-hex digest, no `/`, `../1/<hex>` and an empty name are all rejected;
  - `1.0.0-beta.1` is accepted.
  - Correct.
- `isNPMContentFile`:
  - `0f1/e/...` is rejected;
  - a path with a trailing `/x` is rejected (`len(parts)==3`).
  - Correct.
- `receiveDependencies` with an npm stream: every file is its own marker, so all are installed in the marker pass and an existing file is kept. Correct.
- Farm `npmLockDependencies.markUsed`, `Chtimes` failure: logged and the time is kept. Correct.
- Farm `npmLockDependencies.cacheItems`: walks the shared cache. Correct.
- `prepareRun`:
  - a fresh temp from `lymtemp.Dir()` creates the link;
  - when the shared cache doesn't exist yet, the link dangles, and offline npm treats it as a cache miss, the same as having no cache;
  - a mkdir or link failure returns an error, `runRequest` returns it, and the deferred release frees the lease.
  - Correct.
- `language.prepareRun`, a kind that isn't a `runPreparer`: returns nil, nil. Correct.
- `runRequest`, the run's language plus extras: each is prepared once and its settings join `FinalEnv.Set`. `Set` drops sent entries of the same name (`gaterun/finalenv.go:26-31`), and the row's `run_settings` set no `npm_config_cache`, so nothing conflicts. Correct.

**Findings**

1. LOW, design, `internal/farmlisten/dependencies.go:131-133` (`writeWhole`), reached through `fetchTarball` at `npmlock.go:517-519`.
   - On an npm tarball's digest mismatch, the error names only `filepath.Base(target)`, the 124-character hex tail of the content path. It names neither the lock entry nor the package.
   - `fetchFile` returns the `writeWhole` error unwrapped, so the `what` text ("the tarball of <key>") never reaches it.
   - The uv path named the wheel through its file name; the npm path names nothing a person can act on.
   - Evidence: `dependencies.go:108` (`return writeWhole(target, response.Body, digest)`) and lines 131-133.

2. LOW, design, `internal/farmlisten/npmlock.go:367-379` (`npmPlatformList.UnmarshalJSON`).
   - An `"os": null`, `"cpu": null` or `"libc": null` reaches `UnmarshalJSON` as `null`.
   - `json.Unmarshal("null", &one)` succeeds with `one == ""`, so the list becomes `[""]`.
   - `allows` then returns false (no name matches, and 0 negated entries is not the list's length of 1), so the entry is skipped silently.
   - The farm then lacks that tarball, and `npm ci --offline` fails there instead of the run staying local with a cause.
   - npm does not normally write `null`, so this is low.

3. LOW, design, `internal/farmlisten/npmlock.go:504-512` (`hubNodeArch`).
   - It maps only `amd64` to `x64` and `386` to `ia32`.
   - Go's `ppc64le` is Node's `ppc64`, `mipsle` is `mipsel` and `mips64le` is `mips64el`, yet each is returned under Go's name.
   - On such a farm, every package whose `cpu` lists its architecture is skipped, and an offline `npm ci` there fails.
   - D13 names only `amd64` and `arm64`, hence low.

Tool calls:
1. `internal/fslink/fslink.go` `prepareLink` and the `Dependencies` call sites in `internal/gatecli/farmattempt.go`, to check the link-exists and parent-directory behaviour and how an archive error is handled.
2. The `internal/gatecli/farmattempt.go` `Dependencies` callers (lines 520-546), to confirm a 401/403 archive error becomes a local fallback.
3. The `typescript` `run_settings` in `internal/langtable/languages.yaml` and `gaterun.FinalEnv.Apply`, to rule out an `npm_config_cache` conflict and check which entry wins.

No throwaway repositories created.
