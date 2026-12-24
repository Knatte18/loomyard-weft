```yaml
lens: code-affected-set
outcome: reported
```

Task: code-affected-set lens. I checked what the diff's changes force outside the lines it touches.

**Affected set, per change**

1. **A join on an awaiting WSL machine records the role** (`runJoin`, `finishJoin`, `planSSHJoin`, `recordJoin`).
   - `internal/peercli/doc.go`, `docs/gate-farm.md:199-204` and the opt-in bullet in `pattern/PATTERN-peer-join.md:95-96`: covered.
   - `docs/gate-farm.md:126-128`: general text, qualified later in the same doc, covered.
   - `pattern/PATTERN-peer-join.md:101`: not covered (F2).
   - `lym peer join` help in `cli.go`: partly covered (F3).
   - `lym peer list`, which now meets a machine that joined before any feed task existed: not covered (F4).
   - `lym peer start` help: not covered (F5).
   - `roleText`, `noFarmCause` and `runStart`'s refusal: still true.
   - The PATTERN.md index line: still true.
2. **New signatures of `recordJoin`, `finishJoin` and `WatchLines`**.
   - Every caller is updated: `join.go`, `farmwatch.go`, `peerruns_test.go`.
3. **`errUnnamedDistro` extracted**.
   - Both users share it, and the message is unchanged. Covered.
4. **The Windows script keeps an operator-set `memory`**.
   - `docs/gate-farm.md:55-57` and `:915-918`, `peerengine/doc.go`, `peercli/doc.go:52`, `ramroot.go:26` and the script's own `rem` lines: covered.
   - `ram-root` help: still true.
   - `docs/gate-farm.md:619-638`: not covered (F1).
5. **The feed script ends with `peer start`**.
   - `docs/gate-farm.md:49-51`, both `doc.go` files, and the suffix and placeholder tests: covered.
   - `WindowsSetupRevision` (`setuprecord.go:20-22`) stays at 4. Its comment says it rises "only when" the script changes, so it does not require a rise. An awaiting machine is below revision 4 and gets the new script anyway. No finding.
6. **The farm view names the missing step** (`MissingFarmStep`, `WatchLines`).
   - `docs/gate-farm.md:436`, `peerengine/doc.go:114` and `farmwindow.go`'s header: covered.
   - The mode docs of `lym farm watch`: not covered (F6).
   - The `pattern/PATTERN-daemon-wakeups.md` entry on the window's retry: unchanged and still true.
7. **Stencils, specs, declared PATTERN changes, `Pattern-Departure:` trailers**.
   - The diff touches or declares none.
   - The commit carries a `Root-Cause:` trailer, and each of its three causes matches a hunk.

**Findings**

- **F1. MEDIUM, consistency, `docs/gate-farm.md:621-624` and `:638`.**
  - The section "Settings the Windows script leaves alone" still describes the old memory raise. It says the script "never changes one that is present, bar a `memory` below its target".
  - Line 638 says "`memory` is the operator's own above that target", which implies a smaller value is not kept.
  - Both contradict the new script and the same doc's lines 57 and 918. This is the behaviour the board entry asked to change.
  - Fix: say that a present `memory` always stays, and that the script prints its target beside a smaller or unreadable value.
  - Evidence: `docs/gate-farm.md:621-624`, `:638`; `lymnet/peerengine/windowssetup.go:164`.

- **F2. LOW, consistency, `pattern/PATTERN-peer-join.md:101`.**
  - "Before its question a join asks the machines of the tailnet who they are" has no exception. A join on an awaiting machine now reaches its question without calling `askRound`. Before the diff such a join asked no question at all.
  - Fix: add the exception for a WSL machine that awaits its Windows script.
  - Evidence: `internal/peercli/join.go`, `runJoin`, `if !awaiting { … d.askRound … }`.

- **F3. LOW, consistency, `internal/peercli/cli.go`, the `Long` text of `join`.**
  - The help still says "Before its question the join asks every machine of the operator's tailnet user who it is", and that a named machine is "linked already, or found by this join".
  - The one added sentence covers only when the role takes effect. It omits that such a join asks no one and pins no key, and that a list naming an unlinked machine records nothing. That last case is the only one still needing a second join.
  - Fix: add those facts beside the new sentence.
  - Evidence: the `Long` text of `join` in `cli.go`; `join.go:374-385`.

- **F4. LOW, design, `internal/peercli/list.go`, the `status_feed` branch, with `lymnet/peerservice/discovery.go:401-408`.**
  - After an awaiting join, `lym peer list` sees `record.Joined` with no feed. It then prints `FeedWayForward`, whose first step is `schtasks /run /tn "lym tailnet feed"`.
  - On a new machine that task does not exist until the Windows script has run. The old flow never recorded a join before the script, so this state is new on the main path.
  - The text's second half and `root_steps` do name the script, so the operator is misdirected but not stranded.
  - Fix: while the setup record does not feed the status, have `list` name the Windows script alone.
  - Evidence: `list.go`, `if _, inWSL := d.wsl(); inWSL && record.Joined && !d.ownTailscale()`; `discovery.go:406-407`.

- **F5. NIT, consistency, `internal/peercli/cli.go`, the `Long` text of `start`.**
  - The help says a WSL distribution with neither a farm user nor a recorded mode "records no mode and starts nothing: it prints the Windows script as the missing root step". Once joined, such a machine does start its peer service, and the feed script's new last step relies on that.
  - The sentence was already wrong before the diff. The new step makes it the normal path for a `--send` machine.
  - Evidence: `start.go:165` (`!result.Exception`); `peerengine/start.go`, `Exception = unserving && !next.Joined`; `join_test.go`'s `--send` row, which expects one service start.

- **F6. NIT, consistency, `lymnet/farmserve/modes.go:197-202` and `cmd/lym/farmwatch.go:1-2`, `:24`.**
  - The descriptions of `lym farm watch` list what the view shows and leave out the missing step. `modes.go` says it "reads the server's status record", and `farmWatchCommand`'s comment says it "draws the farm server's status record". It now also reads the peer record and the setup records.
  - Fix: add the missing step to those comments.

**Tool calls**

1. A grep for other texts on the Windows script, the farm window and the memory raise. My context held only the join-related hits.
2. A read of `peerengine/doc.go`, the `lym farm watch` docs in `farmserve`, the memory lines of `gate-farm.md` and the note helpers in `verbs.go`. My context held only diff fragments of the first and none of the others.
3. A read of `internal/peercli/list.go:20-262`. My context held only its tail, and `list` reads the new joined-but-awaiting state.

I created no throwaway repository.
