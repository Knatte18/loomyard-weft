```yaml
lens: code-affected-set
outcome: reported
```

Task: code-affected-set lens, covering what the diff's changes force outside the lines it touches.

**Affected set per change**

| Change | Set checked | Status |
|---|---|---|
| New `lymdirs` release names and credential-dir contents | `lymdirs` docs, `githubclient` docs and comments, `PATTERN-lym-files`, `PATTERN-tent-exits` | `credentialdir.go` comments stale (F3); the rest covered |
| New package `internal/lymrelease` | `docs/overview.md` package tree, leaf and import rules | tree line stale (F1) |
| Plugin mirror moved out of `tools/deploy` | callers, moved test, fslink allowlist, `PATTERN-lym-files` links section, references to `mirrorFiles` and `tools/deploy/main.go` | covered |
| `lym machine release key` and `trust` | group help, `doc.go`, `overview.md`, `PATTERN-cli-cobra` | covered |
| `lym quarry probe` | child-set test, `Long`, `overview.md`, `PATTERN-cli-cobra`, verb-list mentions | covered |
| Hello fields, three frames, `UpdateProbeBound` | pinned-frame test, `farmwire` docs, `farmserve` bound, control dispatch | covered |
| `State` and `Farm` fields, `ReleaseDown` | `DownReason`, `newRelay`, `farmStatusOf`, `farmView`, throttle bar, SSH start, `farm.go` status, `greetAs` callers | covered (`farmView` checks neither `Down` nor `ReleaseDown`; the lease refusal does) |
| Listener end waits for an install | `farmlisten` and `gatecli` docs, "ends once no run is active" mentions | covered |
| `replace-listener` verb | `gatecli/doc.go`, `overview.md`, `farmcore` doc and test, farm group help | covered |
| Kind `release-refused` | `importantKinds`, `hubevents` doc, digest help, `reportcli` doc, digest classing | covered |
| `programs(dev)` and static link | three callers, build tests, deploy package doc, "only route" mentions | platform and prerequisite gap (F4) |
| Dev-build cause | `decide.go`, `farmlisten/release.go` | duplicated (F2) |
| Declared PATTERN changes, trailers, loosened checks | rubric lists none declared; commit log carries no trailers; no existing assertion loosened | nothing to report |

**Findings**

- **F1 — LOW, consistency.** `docs/overview.md:327`: the `internal/lymrelease/` tree line names only the manifest, signature, tree hash, serial and the release directory's reader and writer. The package now also holds the release key, pin and refused record, the plugin mirror and tar, the verified-release check, the probe and the install. Evidence: the line at `docs/overview.md:327` against `internal/lymrelease/doc.go`.
- **F2 — LOW, consistency.** `internal/farmlisten/release.go:26` (`devReleaseCause`) repeats `internal/lymrelease/decide.go:62` word for word. A rewording of one gives two different causes for the same state: the Hello-time seed against an offer's verdict. `PATTERN-code-conventions` asks for one named constant for text that can go stale, though its wording is "name or path". Export the cause from `lymrelease`.
- **F3 — NIT, consistency.** `internal/githubclient/credentialdir.go:38` and `:137` still list only the GitHub token cache and the Slack token file as the directory's contents. The diff updated the same list in `githubclient/doc.go` and `lymdirs` to include the release private key.
- **F4 — LOW, design.** `tools/deploy/main.go`, `programs(dev)`: the static flags apply on every OS.
  - Apple's linker does not support `-extldflags -static`, so a production deploy on macOS would fail to link. I did not run this, and whether macOS is a supported deploy host is unverified.
  - On Linux distributions that package `libc.a` separately, the deploy gains a build prerequisite. My searches found no doc naming it, and I did not check `internal/machinesetup`.

**Outside my lens, unverified:** `internal/lymrelease/installed.go` now declares Claude Code's plugin paths outside `internal/shuttleengine/claudeengine`. The handler should check this against `PATTERN-shuttle-provider-seam`; I did not read that background file.

No throwaway repository was created.

**Tool calls**
1. Grep for farm-record readers, program names and plugin-path or cause literals: the manifest lacked the other consumers of the record and strings.
2. Broad grep for stale descriptions across the tree: docs outside the diff were not in context. The output was too large to use.
3. The same search, narrowed: replaced call 2's truncated output.
4. `farmroute.go`, `farm.go` status and `farmssh.go` spans: readers of `record.Farms[0]` that call 1 found.
5. Grep of package docs and comments listing credential contents, event kinds and quarry verbs: those docs were not in context.
6. Grep for event-kind lists and the farm group's help: consumers of the new kind and verb that were not in context.
