```yaml
lens: code-affected-set
outcome: reported
```

Task: lens `code-affected-set`. For each thing the diff changes, find what calls, reads or describes it, and report members left wrong.

Limit on coverage: my sixth and last tool call returned about 40 KB, and only its first 2 KB was shown. Items marked **(open)** depended on the rest and are not settled.

## Affected sets

| # | Change | Set found | State |
|---|---|---|---|
| 1 | `cmd/lym/testonlycode_linux_test.go` comment | `testOnlyCodeAllowed` entries, `PATTERN-test-only-code` | covered |
| 2 | `running-tests.md`, failing git call is `tier1` | `PATTERN-test-speed`, `tierpurity_test.go` tokens, `test-suite-timing.md:74` (kept on purpose as a past record) | covered |
| 3 | `buildinfo` test imports nothing | `buildinfo/doc.go:6-13`, `buildvcs/doc.go:13`, `docs/overview.md:424`, `docs/shared-libs/README.md:57`, `PATTERN-leaf-packages.md:12,25`; no text found still names the old test for `buildinfo` | covered, except finding 4 |
| 4 | `gatecli/stepsdoc.go` guard-tier wording | `impactset/guards.go:223-299`, `impactset/doc.go:58`; no other text found that derives a guard's tier from its build tag alone | covered |
| 5 | `finalize_queue_bisect_test.go` comment | `spentFixerSeats` fake, board entry `bisect-test-fixer-fake` | covered |
| 6 | `lymcwd/enforcement_test.go` drops `configsync` | `fabricvocab` owners, `weftnameImportOwners`, `docs/overview.md:124-127`; no leftover carve-out in the Markdown searched | covered |
| 7 | `llmkit.go` `tier3` wording | importers, `PATTERN-test-isolation`, `PATTERN-test-speed`; the only `//go:build llm` mentions left are `shuttlecli/modelpin_test.go:3,18` | covered, except finding 5 |
| 8 | `PATTERN-child-processes`, `os.Executable` sites | all direct callers, `selfexec/doc.go:12` | covered, except finding 6 |
| 9 | `PATTERN-cli-cobra` package list | every `internal/*cli` and `*engine` directory | covered |
| 10 | `PATTERN-config-layers` direct reads | `hubreconcile`, `configsync`, `configcli`, `dobbyengine/autonomycells.go`, `hubgeom/cellkeys.go`, `gateslot/config.go`, `claudeengine/accountmigrate.go` | finding 3 |
| 11 | `PATTERN-daemon-wakeups` fixed waits | discovery loop, orch watcher, `loadturn.go`, `windowshost.go`, shuttle `Wait` | finding 1; shuttle's bound **(open)** |
| 12 | `PATTERN-lym-files` lock ignores | `fabriccore/clonerules.go:22-34`, `fabricengine/recordsgit.go` | finding 7; other ignore writers **(open)** |
| 13 | `PATTERN-reed-panes` display-only options | `reedengine/doc.go:176-181` and every `@lym_*` reader | finding 2 |
| 14 | `PATTERN-fabric-boundary` owner set | `fabricvocab.owners`, `weftnameImportOwners` | covered |
| 15 | `PATTERN-peer-join` admission rules | `peerservice` code; `docs/gate-farm.md:282-320, 488-510` agrees in the lines my search matched | covered; `docs/security.md:95-101` **(open)** |
| 16 | Commit message | three claims, no trailers | covered |

## Findings

1. **MEDIUM, consistency.** `pattern/PATTERN-daemon-wakeups.md`, discovery-loop bullet.
   - The bullet bounds the loop's fixed-interval spawns to one `tailscale` a minute, or one every ten seconds after a failed read. The loop also spawns `ssh`.
   - `loop.refresh` calls `l.dialSSHPeers(false)` on every pass. That runs `ssh` for each peer with an SSH destination and no direct link, with no backoff.
   - The exception therefore admits less than the code does.
   - Evidence: `lymnet/peerservice/discovery.go` (`refresh`), `lymnet/peerservice/sshlink.go` (`dialSSHPeers`, `dialSSH`).

2. **MEDIUM, consistency.** `pattern/PATTERN-reed-panes.md`, "Display-only options".
   - The added sentence "That list also names every option a Go decision may read." is false for the list in `internal/reedengine/doc.go:176-181`.
   - Go reads these options, which that list lacks:
     - `@lym_paused`: `pausedwindow.go:21,89,100`
     - `@lym_strands`: `windowtarget.go:17,52`, `serverpanes.go:14`
     - `@lym_hidden`: `window.go:43,185`, `windoworder.go:48`
     - `@lym_shell_check_failed`: `windoworder.go:48,77`
     - `@lym_own` and `@lym_group`: `ownwindow.go:52,87`
     - `@lym_overview`: `follow.go:58,122`
     - `@lym_bindings_build`: `bindings.go:236`, where `bindingsStale` decides on it
   - Read as a rule, the sentence makes these reads violations. Either complete the `doc.go` list or drop the sentence.

3. **LOW, consistency.** `pattern/PATTERN-config-layers.md`, admitted direct reads of a layer file.
   - Two readers fit neither admitted case (a rewrite or comparison, or a lookup over tracked files that marks unread ones).
   - `retiredFarmSlots` reads the machine file directly to find a retired key and warn, and returns 0 on a read error: `internal/gateslot/config.go:408-430`.
   - `printModule` and `printAll` print a layer file's bytes: `internal/configcli/configcli.go:48-70, 98-125`.
   - I judged this from my notes on the rule text, so check its exact wording before acting.

4. **NIT, consistency.** `pattern/PATTERN-leaf-packages.md`, "Sets held by a test".
   - It says of every listed package that the test's allowlist is the set. The new `buildinfo` test has no allowlist and refuses every import.
   - Evidence: `internal/buildinfo/leaf_enforcement_test.go:2,17`.

5. **NIT, consistency.** `internal/shuttlecli/modelpin_test.go:18`.
   - The comment says the constant "is declared in a `//go:build llm` file". The diff moved `llmkit`'s wording to `tier3`, and this one kept the old tag. I did not open the file that declares the constant.

6. **NIT, consistency.** `pattern/PATTERN-child-processes.md`, `os.Executable` sites.
   - `cmd/testtiming/redundancy.go:236` re-runs its own program through `os.Executable` and is not listed. It is a developer tool and not the `lym` binary, so one word of scope would settle it.

7. **NIT, consistency.** `pattern/PATTERN-lym-files.md`, "lym writes no ignore of a lock file's name".
   - `seedWeftArtifactExcludes` writes the records lock directory, `fabriclayout.RecordsLockDirName + "/"`, to `.git/info/exclude`: `internal/fabricengine/recordsgit.go`.
   - The sentence holds literally, since that is a directory. A reader could still take it to bar this line, so name the exception.

## Open points for the handler

- Does the dialog watch (`internal/shuttleengine/dialog.go:61`) or `startHoldReleased` (`send.go:1017`) capture a pane more often than every `shuttle.liveness_every_n_polls` polls? If so, the shuttle bullet in `PATTERN-daemon-wakeups` is wrong.
- Does `docs/security.md:95-101` agree with the restored WSL and relay rules?
- Does any other writer of `.git/info/exclude` or a `.gitignore`, `boardengine` included, name a lock file?

## Tool calls

1. Searched docs and code for leftover wording on `configsync`, `buildinfo`, the `llm` tag and guard tiers: not in my context.
2. Read `cellkeys.go`, `gateslot/config.go`, `configcli.go` and other config readers: their bodies were not in my context.
3. Searched `reedengine` for every user option and its readers: needed to confirm finding 2.
4. Read shuttle's `Wait` and searched for references to the changed PATTERN files: neither was in my context.
5. Searched the peer docs, `os.Executable` claims and old test name: not in my context.
6. Read `recordsgit.go`, the dialog watch, the PATTERN diff and the security and farm docs: only the `recordsgit.go` part was shown.

I created no throwaway repository and changed no file.
