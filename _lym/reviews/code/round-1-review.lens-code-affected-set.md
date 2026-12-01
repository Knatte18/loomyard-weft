```yaml
lens: code-affected-set
outcome: reported
```

Task: code-affected-set lens, meaning what the diff forces outside the lines it touches.

**Per change, the set found**

| Change | Set | Covered |
|---|---|---|
| Trailer and correspondence helpers and `ErrInvalidSnapshotTag` move to the core; `anchor.go` and three test files deleted | Go callers, `errors.As` sites, `export_test` shims, `TaskCommitOf` caller in `reportengine`; names in `pattern/` and top-level docs | Covered. `docs/benchmarks/test-redundancy.md` still lists removed tests; it is a generated report, not raised |
| `commitWeftLocked` re-signed; `commitBothSides`, `refuseSecretPaths`, `weftCommitPathspec` removed | Callers, `export_test` shims, pathspec-coupling test comments, fabric `doc.go`, `secretpath.Describe` (still used by `websterengine`) | Covered |
| Never-committed and secret refusals are now `*fabriccore.Refusal` | Type consumers (all inside `fabricengine`; no caller of `Commit` sits in an action runner), message bytes | Covered |
| `Action.AllowEmpty`, new `Snapshot.Commit` and `Snapshot.AnchorChange`, new action kinds | Engine runners | Covered |
| Anchor rules and anchor change flow | `fabriccli` `Apply` caller, `MoveInProgress` callers in `hubgeom`, `adoptcli`, `dobbyengine`, `orchcli` (signatures unchanged) | Covered |
| Records layout and probe rules; `originLayout` embeds the core type | `cloneflow.go`; `LocalRef` and `oneRepositoryNamespace` keep other callers; `cmd/lym` allowlists naming `recordsprobe.go` still apply | Covered |
| Records reads rules; `underAnyPathspec` removed | Callers | Covered |
| `export_test.go` aliases removed; `countKind` and board helpers deleted; `plantRunTransition` re-signed | Callers | Covered |
| Live-state matrix runs one anchor | `livestate_*_test.go` comments and tables | Two members left wrong (findings 1 and 2) |
| `scankit` helpers and import guards | Package comment, `PATTERN-test-speed` guard markers, `PATTERN-test-isolation` kit import bans | Covered |
| `testOnlyCodeAllowed` comment | Board entry's "Added by the parent", `PATTERN-test-only-code` | Covered |
| Declared PATTERN changes | `PATTERN.md` lines for `fabric-boundary` (changes) and `fabric-core` (adds) | Both landed with the declared text |
| Other quotes of the old `fabric-boundary` rule | `PATTERN.md`, `pattern/` | None left wrong. `PATTERN-leaf-packages` line 111 is still true |
| `fabriccli.InstallRequiredSeams` and `fabriccore.RefuseUnsupplied`, cited by the new background file | Definitions | Both exist |
| Commit messages and departures | `git log` over the range | No `Pattern-Departure:` trailers, so none to judge |
| Stencil wording | No stencil changed | Not applicable |

**Findings**

1. **NIT, class `consistency`**, `internal/fabricengine/livestate_doc_test.go:86,89,95,122`
   - The re-anchoring of the sabotage-proof rows ate the space after `--`. The lines now read `x "backend" --Pull must refuse…`, `--remove must…`, `--cleanup must…` and `--validateWorktreeSlug refuses…`, which look like command-line flags.
   - The untouched rows keep `-- `, for example line 74 (`x "backend" -- reconcile removed…`).
   - Evidence: grep of the file for `" --[A-Za-z]` returns those four lines.

2. **NIT, class `consistency`**, `internal/fabricengine/livestate_verbs_test.go:1023`
   - The clone-reset `Expect` comment still says "its links, at either anchor". `anchors` now holds only `backend`, so the loop below it runs once.
   - Evidence: lines 1021-1031 of that file, and `var anchors = []string{"backend"}` in `livestate_matrix_test.go`.

Outside my lens: `secretRefusal` carries over the base wording `fabric.yaml's secret_paths` rather than the full key `fabric.secret_paths`. It is unchanged text that D5 keeps byte for byte, so I did not raise it.

**Tool calls**
1. `git log` with message bodies over the range: the manifest had only subjects.
2. Grep for `Describe`, `LocalRef`, `oneRepositoryNamespace`, `RefuseUnsupplied`, `InstallRequiredSeams` and `fabriccore.Refusal` consumers: other callers were not in the manifest.
3. Grep of `PATTERN.md`, `pattern/`, docs and tests for moved or removed names and the old rule line: not searched for docs before.
4. `PATTERN-test-speed` lines 150-180, plus greps of `PATTERN-sole-parsers` and `PATTERN-fabric-boundary`: only matching lines or the diff were in context.
5. Grep of `livestate_*_test.go` for anchor wording, plus `SecretPathsKey`: only the diff hunks were in context.
6. `sed` of `livestate_verbs_test.go` lines 1015-1032 and `livestate_states_test.go` lines 76-82: untouched lines around the grep hits.
