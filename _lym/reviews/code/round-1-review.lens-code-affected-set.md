```yaml
lens: code-affected-set
outcome: reported
```

Task: the `code-affected-set` lens, covering what the diff forces outside the lines it touches.

**List: each change, its affected set, and whether it is covered**

1. **`ReadPeerRuns` → `ReadPeerStatus`, and the new `WritePeerRuns` signature.** All covered.
   - Callers: `cmd/lym/farmwatch.go`, `internal/viewcli/farm.go`.
   - Tests: `hubview/gateruns_test.go`, `peerruns_test.go`, `ownuser_integration_linux_test.go`, `ramroot_integration_linux_test.go`.
   - Rule document: `PATTERN-sole-parsers`.
   - The remaining `ReadPeerRuns` hits are the unrelated `hubview.Hub` field.
2. **`PeerRunLines` → `WatchLines`, with new lines.** `farmwatch.go` and the tests are covered. One statement in `docs/gate-farm.md` is not (finding 2).
3. **`peer-runs.json` gains `connected`, so the record's meaning widens.**
   - Covered: `farmserve/doc.go`, `netdirs.FarmStatusRecordName`, `docs/gate-farm.md`.
   - The hub view reads runs only, so `docs/hub-view.md` still holds.
   - `PATTERN-tolerant-records` holds: old readers ignore the key, and a missing key reads as nil.
   - Not covered: the `lymdirs` twin comment and other descriptions (finding 3).
4. **`newDialer` becomes a method, and `server.links` is new.** Both call sites, `serve.go` and `link.go`, and the test's `server` literal are covered.
5. **The `watch -window` flag.** `runFarm`, `RunMode`'s documentation, the unknown-mode refusal and `docs/overview.md`'s `farm.go` line are covered. The file comment of `farmwatch.go` and the comment on `FarmWatchMode` are not (finding 3).
6. **New file `peers/farm-window.sh`.**
   - Covered: `netdirs`, `dirs.go`, `peerengine/doc.go`, `docs/gate-farm.md`.
   - Not covered: `PATTERN-lym-files`' list of the peers directory (finding 1).
7. **The logon window, step 8 and the removed titles.**
   - Covered: `docs/gate-farm.md`'s setup list and watching section, and `PATTERN-daemon-wakeups`.
   - Still true as written: `gate-farm.md:97`, `:269` and `:530`, `probe.go`'s `restartWSLStep`, `parkedWayForward` and `docs/overview.md:1275`.
   - The guard list in `daemonwakeups_test.go` never held `windowssetup.go`, and the new wait is shell text, so it needs no entry.
8. **`WindowsSetupRevision` 3.** `start_test.go` uses the constant, and no document quotes the number. Covered.
9. **`HubRecords`, `HubPathKey` and `hubRecordsPattern` removed.** No reference is left. Two exported constants lost their only outside user (finding 4).
10. **Stencils, declared PATTERN changes, commit trailers.**
    - No stencil describes this behaviour, and no PATTERN change is declared.
    - The removed `TestHubPathKey…` test and the replaced `lymfarm SSH` ban each have a `Loosened-Check` line. A `Root-Cause` line is present.

**Findings**

1. **MEDIUM, consistency: `pattern/PATTERN-lym-files.md:135-138`.** The rule document lists what the peers directory holds, but not the new `netdirs.FarmWindowScriptName`.
   - The list names the peer setup script and the Windows script. The diff adds a third script there and leaves the list as it was.
   - Evidence: `pattern/PATTERN-lym-files.md:135-138`, `lymnet/netdirs/netdirs.go:87-89`, `lymnet/peerengine/setup.go:107`.
   - Fix: add a sentence saying that on a WSL farm machine the directory also holds the farm window's script, which the logon task's window runs.

2. **LOW, consistency: `docs/gate-farm.md:306`.** The document says a farm whose peer setup script ran before the status directory existed "shows nothing until the script runs again". The view now shows a wrong state there.
   - With no record, `WatchLines` prints "The farm is not running: no farm server runs on this machine.", even while a server runs.
   - The operator needs that caveat most now that the first line is the farm's stated status.
   - Evidence: `lymnet/farmserve/peerruns.go:113-115` and `:152-153`.
   - Fix: say that the view then reports the farm as not running although a server may run.

3. **LOW, consistency: comments that still describe the record or the watch view as runs only.**
   - `internal/lymdirs/dirs.go:489` is the clearest. It repeats the old sentence, "It names each run the farm server runs for a peer", which the diff corrected in its twin at `lymnet/netdirs/farmnames.go:44`.
   - `cmd/lym/farmwatch.go:1` and `lymnet/peerengine/sshwords.go:6` describe `lym farm watch` as showing only what the server runs for its peers. Both files are in the diff.
   - The same narrowing stands in `lymnet/farmserve/serve.go:40` and `:171`, `lymnet/netdirs/netdirs.go:167`, `internal/lymdirs/dirs.go:480`, `internal/lymdirs/doc.go:28`, `pattern/PATTERN-lym-files.md:148` and `docs/overview.md:312`.
   - Fix: correct the first three, and add the connected peers to the others where they define the record.

4. **NIT, consistency: `internal/standalonestate/standalonestate.go:25`.** `HomeStateSubdir` is exported but now used only inside its own package (`:226`).
   - The removed `hubRecordsPattern` was its only outside user. `LymDirName` at `:28` likewise has no outside user left.
   - Fix: unexport both.

**Tool calls (4)**
- A search for users of `HomeStateSubdir`, `LymDirName`, the setup script names and `RecordFileName`: the manifest lacked the other users of the removed pattern's parts.
- A search for descriptions of the status record, plus the guard list in `daemonwakeups_test.go`: neither had been searched for.
- A search of the documents for the logon task and its window: `docs/overview.md:1275` was not in context.
- An extract of the first search's saved output, with `docs/overview.md:312` and `:1262-1285`: the first output was cut off.

I created no throwaway repository.
