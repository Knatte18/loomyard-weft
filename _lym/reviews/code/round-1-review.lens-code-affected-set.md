```yaml
lens: code-affected-set
outcome: reported
```

Task: code-affected-set, what the diff's changes force outside the lines it touches.

**Per change, the set I found**

1. **Removed verbs** (`lym gate farm pair`, `lym gate farm start`, `--repin`)
   - Set: messages, notes, docs, patterns, creel, `tools/deploy`.
   - Covered. They remain only in the list in `cmd/lym/removedverbs_test.go` and in `docs/research`.
2. **`gate.farm.ssh` loses its last reader**
   - Set: `gateslot/doc.go:146`, `docs/gate-farm.md:116` and `:525`, `docs/overview.md:1289`, the config tests.
   - Covered. Those docs say it decides nothing.
3. **Removed `farmcore` start and join decisions** (`StartDue`, `JoinDue`, `MayJoinFarm`, `StartRetry`, `JoinRetry`)
   - Set: callers, `farmcore/doc.go`, `PATTERN-leaf-packages.md`, `docs/overview.md`.
   - Callers and package doc are covered. The pattern file and the overview are **not covered** (finding 2).
4. **Removed lacking-package notice** (`recordFarmLacking`, `farmLackingWarning`)
   - Set: code, `PATTERN-sole-parsers.md`.
   - The code is covered. The pattern file is **not covered** (finding 1).
5. **The peer service starts, stops and updates the server**
   - Set: `farmlisten/state.go`, `scheduler.go:480`, `serve.go:383`, `rootrules.go:101`, `peercli/cli.go`, `peercli/doc.go`, `peercli/join.go:609`, `docs/gate-farm.md`, `docs/overview.md:1306`.
   - Covered, except the `farmlisten` down reason (finding 3).
   - The join text "Its farm server stops, which ends the runs on it." agrees with `keepAndStart`, which stops the unit.
6. **Failed release record and the new `peer list` keys**
   - Set: writer, `peer list`, `peer start`, `peercli/doc.go`, `PATTERN-lym-release.md:29`, `docs/gate-farm.md:417`.
   - Covered.
7. **Policy file and login words** (`LoginKey`, `ReleaseKey`, `release-install`, `start`, `stop`)
   - Set: `modes.go`, `peers.go`, `sshwords.go`, `PATTERN-gate-farm.md:66`, the docs.
   - Covered.
8. **`AllowTcpForwarding no`, setup revision 5, dropped `boot` value and `BootIDFile`**
   - Set: `setup.go`, the setup record tests, `docs/gate-farm.md:277`.
   - Covered. No `BootIDFile` or `boot=` remains.
9. **Restart on another installed build**
   - Set: `peerservice/doc.go`, `docs/gate-farm.md:326`, the refusal in `farmconn.go:372`.
   - Covered as descriptions. I did not judge the behaviour, which another lens owns.
10. **Deleted files and removed top-level tests**
    - Set: every mention by name in Go, Markdown and TOML files; for the tests, every tracked file.
    - Covered. The only hits for a deleted file's name are `internal/adoptcli/deploy.go` and its test, which are other files.
11. **Commit messages**
    - The four `Loosened-Check:` trailers name the tests the diff loosens. I found no pattern departure that lacks a trailer.
12. **Stencil wording**
    - No finding. My searches of `contracts/` were limited to the removed verbs.

**Findings**

1. **BLOCKING, consistency, `pattern/PATTERN-sole-parsers.md:28`**
   - Summary: The rule names a parser and a writer that the diff deleted.
   - Evidence: The line reads "A hub's farm lacking-package notice: `internal/gatecli`, through `farmLackingWarning`, with `recordFarmLacking` its one writer." Neither name exists in any Go file at HEAD, and both exist in the Go files of the base. The diff does not touch this pattern file.
   - Severity: BLOCKING is my reading of the rule that any PATTERN violation blocks. If you treat a stale entry as less than a violation, it is MEDIUM.
   - Fix: Delete the line.

2. **MEDIUM, consistency, `pattern/PATTERN-leaf-packages.md:217` and `docs/overview.md:313`**
   - Summary: Both still say `farmcore` decides the farm server's starts, a decision the diff removed.
   - Evidence: The pattern says "the listener's and the farm server's starts", and the overview says "the listener's and farm server's starts". The diff removes `StartDue`, `StartFacts` and `StartRetry` from `lymnet/farmcore/listener.go`, and drops the same words from `farmcore/doc.go`. The decision now stands in `decideServerStep` in `lymnet/farmserve/serverkeeper.go`.
   - Fix: Name only the listener's starts in both places.

3. **MEDIUM, consistency, `lymnet/farmlisten/state.go:143-147`**
   - Summary: The new way forward promises that "`lym peer list` on the farm machine names what keeps its server down", but for most causes it does not.
   - Evidence:
     - `addFarmReleases` (`internal/peercli/list.go`, about lines 178-203) names only a failed put-in release, refused releases and unreadable records.
     - Any other failed start, own-user mode included, only reaches the log through `keep()` in `lymnet/farmserve/serverkeeper.go`. Examples are a failed start probe or a missing own-user unit.
     - The base text pointed to the start log and to `lym farm --probe`, which "lists every cause". The new text drops both.
   - Fix: Have `lym peer list` name the server's last start failure, or have the message also name the log or the probe that does.

**Tool calls (6)**
1. Grep for `farm.ssh`, deleted file names and swap-back or pinning wording: my context held only a summary of the earlier search.
2. Grep for removed declarations still mentioned, and for exports without a reader: not in the manifest.
3. Grep for text on who starts, stops or updates the farm server: the manifest listed no such search.
4. The lacking-notice names, `farmcore/doc.go`, `PATTERN-leaf-packages.md`, `overview.md:313`, `rootrules.go` and the join text: hits from calls 2 and 3 whose text I lacked.
5. Backquoted names in the pattern files and `docs/gate-farm.md` checked against Go code at HEAD and at the base: not in the manifest. Its second half, on deleted files and tests, failed on a git pathspec error.
6. The `farmcore` diff, and the failed half of call 5 run again: it confirmed finding 2 and found no stale mention of a deleted file or test.

I created no throwaway repository.
