```yaml
lens: code-affected-set
outcome: reported
```

Task: the code-affected-set lens. For each change the diff makes, I found what reads, calls, documents or rules on it, and checked whether the diff leaves any of it wrong.

**Per change: what reads it, and whether it stays right**

- **`runShow` / `describeArea` signature change** (`internal/areacli/show.go`). The only callers are the cobra closure in `showCmd` and `describeArea` itself. Covered.
- **`hostGeometry` replaced by `gatherMachine` + `hostGeometryOf` in show.** The other callers, `inside.go:111` and `start.go:86`, still use `hostGeometry` unchanged. Covered.
- **New `contract` key in `lym area show` output.**
  - `area_test.go:756` decodes only `rules` and stays valid.
  - No other Go reader of the show output keys exists.
  - `docs/overview.md` and `docs/area-contract.md` describe the key. The diff updates both.
  - Two research studies under `docs/research/platform/` mention `area show`. They are snapshots and are not touched.
  - Covered.
- **`--task` flag and `Short`/`Long` help text.** No test or doc asserts the old `Short` text, and the docs name `--task`. Covered.
- **`describeSession` locates the worktree through `lymcwd.NamedWorktree`** (commit c43c00caa). This follows `pattern/PATTERN-cwd-resolution.md:15`. But three things describing show's behaviour become wrong (finding 1):
  - The areacli package invariant at `internal/areacli/doc.go:7`.
  - The new doc lines at `internal/areacli/doc.go:21`.
  - The change description's design-decision bullet.
- **`areaengine.ContractOf`, `Contract` and the `hostExits` table** (new). Readers are show.go, `areaengine/doc.go` and `contract_test.go`. `PATTERN-closed-area` says "host exits are supervisor verbs", and the table is keyed by `Verb` constants. Covered.
- **`export_test.go` `ServedVerbs`.** Only `contract_test.go` reads it. Covered.
- **The session's connect set, as `docs/area-contract.md` describes it.** `SessionRuleset` adds a connect grant on the farm directory, and show always names it. The doc's Sockets list leaves it out (finding 2).
- **Declared PATTERN changes.** None are declared, so there is nothing to check.
- **Commit messages and departures.** There are no `Pattern-Departure:` or `Loosened-Check:` trailers. The two `fix:` commits have no `Root-Cause:` trailer, but the record does not ask for a bug fix, so that is not a finding.

**Findings**

1. **BLOCKING**, design.
   - Location: `internal/areacli/show.go` (`describeSession`, the `lymcwd.NamedWorktree` call).
   - Summary: a host verb now reads a file under the hub root with symbolic links followed. That breaks the package invariant and makes the diff's own doc and change description false.
   - Evidence:
     - `lymcwd.go:101-102`: `NamedWorktree` calls `NamedWorktreeThrough(hubPath, name, os.ReadFile)`.
     - `anchor.go:181-183`: that reads `<hub>/<task>-weft/.lym-anchor`.
     - `internal/areacli/doc.go:7` says "It reads nothing under it but that switch, opened with no symbolic link followed."
     - The new `doc.go:21` line says "show reads nothing in the hub for it."
     - `_lym/landing/summary.md` says a process outside the area "reads nothing under the hub root except through the no-link openers."
   - Consequence: a process inside the area could plant a link or a FIFO at that path. show runs on the host, so it would read a file outside the hub or hang. `ValidateAnchorRel` (`anchor.go:58-66`) quotes the raw content in its error, which would print that file's content.
   - Fix: read the anchor with a reader that follows no symbolic link. `lymcwd.NamedWorktreeThrough` with an `areaengine.OpenRegularBeneath` reader does this, as `internal/slackcli/wiring.go:268-285` does, and it still satisfies PATTERN-cwd-resolution.

2. **LOW**, consistency.
   - Location: `docs/area-contract.md`, the "Outside: the exits" Sockets bullet.
   - Summary: the page says a process connects "only to" the supervisor's socket, the message-socket folder and the area file's sockets. A narrowed session's contract also lists the hub's farm directory under `connect`.
   - Evidence: `internal/areaengine/session.go`, `SessionRuleset` (`builder.add(places.FarmDir, AccessResolveUnix, …)`), and the diff's `show.go` `describeSession` (`FarmDir: filepath.Join(fabriclayout.HubScratchDir(hubPath), lymdirs.FarmDirName)`).

No throwaway repositories were created.

Tool calls:
1. Grepped callers of `runShow`, `describeArea` and `hostGeometry`, files naming "area show", and readers of the show output keys. The manifest did not cover callers outside show.go or the doc and test readers.
2. Grepped the `area_test.go` show assertions, `pattern/PATTERN-cwd-resolution.md` on `NamedWorktree`, and the `PATTERN-closed-area` entry. This was to check whether the test reads the output shape and what the cwd rule requires.
3. Grepped for readers of the old help text and read the show test body at `area_test.go:745-775`. This was to confirm what that test asserts.
