```yaml
lens: code-affected-set
outcome: reported
```

Lens `code-affected-set`: what the diff's changes force outside the lines it touches.

**Affected sets**

| Change | Set found | State |
|---|---|---|
| `Hello` fields, frames 21–24, new messages | `TestDecodePairing`, `serve_test` `TestRun`, `farmwire/doc.go`, listener and farm routing | covered |
| `ProvisionState` now also sent for a key mismatch or a refused push | its doc comment in `farmwire/provision.go` | stale (finding 3) |
| `refuse-release` mode and flag | `runFarm`, usage line, `cmd/lym` doc comment, `farmwire` docs, frozen-contract test, start script | covered |
| `Farm.BuildDown` | `DownReason`, `causeRefusal`, `farmStatusOf` in `gatecli/farm.go`, `farmroute.go`, `farmssh.go`, `hubview.readFarmQueue` (reads queue and host only) | covered |
| `--repin`, socket repin message | `runFarmStart`'s caller, `Long` text, `farmdoc.go`, `farmlisten/doc.go`, `TestSocket_TentedPeer` | covered |
| Start script branches | script header comment, `startFarmOverSSH` doc, `farmStartCmd` text, `farmdoc.go`, `docs/gate-farm.md`, `docs/overview.md`, `TestStartScript` | covered |
| Farm reuses the release, lock and update-prefix names in its install directory | `lymdirs` comments | stale (finding 2) |
| New directory name in the install directory | `lymdirs`, leftover sweep, `farmserve/doc.go` | not covered (finding 1) |
| `PATTERN-lym-release` (declared add) | `PATTERN.md` line matches the declared text; background file exists; the tests it names exist | landed |
| Release push travels caller to farm | `PATTERN-gate-farm` "of the caller's files only …" | no violation: the rule is scoped to sending a gate tier run |
| `StoreKey` | `EnsureKey`, `releasekit` | covered |
| Commit trailers | no `Pattern-Departure:` trailer in the range | nothing to judge |

No stencil changes in the range.

**Findings**

1. **BLOCKING, design: `internal/farmserve/release.go:31` (`asideReleasePattern`), used in `promotePrevious`.**
   - `farmserve` composes its own directory name, `lym-release.aside-*`, in the install directory. `PATTERN-lym-files` says placed files and directories are named only by `lymdirs`.
   - `removeUpdateLeftovers` (`update.go`) globs only `lymdirs.FarmUpdatePrefix*`, so no start ever removes these directories.
   - One stays behind when `promotePrevious` is cut after `MkdirTemp`, when either rename fails (both return without removing `aside`), or when the final `RemoveAll` fails.
   - This contradicts `farmserve/doc.go`: "A start removes what an earlier server left in the install directory of releases it received or stored."
   - `store` already uses `FarmUpdatePrefix` for its own aside directory, which the sweep covers.

2. **LOW, consistency: `internal/lymdirs/dirs.go`, comments on names the farm now reuses.**
   - `ReleaseInstallLockName` (about lines 59–61) says the lock is "in the release directory that an install holds". The farm takes it in the install directory itself, beside the release directory (`release.go` `lockReleases`).
   - `FarmUpdatePrefix` (about lines 552–553) says it is the name the farm "receives an update's binary under". It now also names plugin spools (`push.go`) and the staging and set-aside release directories (`release.go` `store`).
   - `ReleaseDirName` and its file names place the directory under the per-user state directory, written by a deploy or a listener's install. The farm now writes one in its install directory too.

3. **NIT, consistency: `internal/farmwire/provision.go:24`.**
   - The comment says "`ProvisionState` is the farm's answer to a Provision, or to a caller of another build."
   - The farm now also sends it, down, to a caller of another release key (`takeReleaseHeld`), a refused push (`refusePush`) and a failed migration store (`storeRunningRelease`).

**Tool calls** (no throwaway repository created)

1. Grep for readers of the farm state fields, cited test names and farm directory names: the manifest held no consumers outside `farmlisten`. The output was too large to use beyond its preview.
2. `pattern/PATTERN-gate-farm.md`, `PATTERN-lym-files.md`, the `lymdirs` comments and the `ProvisionState` comment: none were in context.
3. Grep of `docs/` for farm behaviour statements: only the diff hunks and one section had been read.
4. Read `hubview/gateruns.go`, `gatecli/farm.go`, `farmroute.go` and `farmssh.go`: these consume the state record and were not in context.
5. Grep for the tests `PATTERN-lym-release.md` cites and for release mentions in docs: the test files were not read.
6. Grep of `docs/` and `pattern/` for testkit listings, to see whether `releasekit` needed an entry: not in context.
