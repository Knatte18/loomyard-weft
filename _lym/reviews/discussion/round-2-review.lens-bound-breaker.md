```yaml
lens: bound-breaker
outcome: reported
```

Task: bound-breaker lens on the round-2 discussion record. I broke nine claims.

**Claims attacked**

| Claim | Result |
|---|---|
| D1: untented runs take the caller from the environment's strand name, with no boundary | held |
| D2: a request to another hub's daemon is refused by placement | held |
| D2: `--` before positionals stops flag parsing | held |
| D2/D3: the slug is matched against fabric's worktree list before `NamedWorktree` | held; an agent-written `.lym-anchor` is also validated by `ValidateAnchorRel` |
| D3: `drift defer` admits the caller, reach first and then the permit | held |
| D3 Bound: no row writes git or Bolt files beyond board and config | broken (F3, F4) |
| D4 Rationale: Executable and Sourced file keys, plus `env`, are the ones whose values run | broken (F1) |
| D4: a key or a path under it is refused, so classified keys cannot be changed | broken by an ancestor `--unset` (F5) |
| D4 Bound: a key added later with one of these categories is refused with no change | held for correctly classified keys |
| D4: every key still settable has a stated bound | broken (F1, F6) |
| D5: tenting state on, or n/a, or a lone `tenting=true` | held |
| D6: a path that resolves outside an open `os.Root` fails | held |
| D6 Bound: reads only one sandbox task's two roots | broken (F2) |
| D6: under `.lym/`, only `logs/`, `loom/` and `shed/` | held while the root is the real one (F2) |
| D7: the driver gets no foreign strand name | held |
| D7: "That driver outlives the child", as the account of what is left running | broken (F7) |
| D7: 8 MiB for each stream | held; creel's client takes a 64 MiB line |
| D7: an exchange past the cap leaves the child running | held |
| Constraint: every slug-carrying, non-orch session is refused `run_settings`, profile and account changes | broken for a triage role (F8) |
| Constraint: every default-layer write passes `hubWriteRefusal` | held |
| Constraint: n/a starts sessions unconfined | held |
| D2: "an orchestrator" is refused | broken for a numbered orch role (F9) |

**Findings**

**F1. BLOCKING, design, D4 (refused-key bullets, Rationale and Bound).** A command-valued key passes every D4 rule.
- `desktop.window_command` is a "shell command run after lym opens a window", but it is classified `CategoryMachine`.
- Counterexample: `lym sandbox lyt config desktop --set window_command='<anything>' --layer default` on a tented sandbox. The module is neither `creel` nor `env`, and the key is neither Executable, Sourced file, Guard nor Confinement.
- The next untented lym process that opens a window in the sandbox runs the value through the platform shell. That is a tent escape, and the board entry demands exactly this refusal.
- `desktop.buttons` is also Machine, while the sibling `reed.buttons` is Executable.
- Evidence: `internal/desktophook/config.go:36-37,58-60`; `internal/desktophook/window.go:61-65,96-101`; `internal/reedengine/config.go:80`.
- Fix: refuse the `desktop` module whole, as `env` is, or refuse every Machine key. Alternatively, reclassify the two keys as Executable, provided the machine layer may still set them. Add a criterion row.

**F2. BLOCKING, design, D6 (root opening and Bound).** The roots themselves are agent-writable names, and `os.OpenRoot` follows links in the directory name.
- The agent policy gives a sandbox's tented session write access to its whole worktree and its whole records worktree.
- Counterexample: the caller files a sandbox task whose agent runs `mv _lym x; ln -s ~/.local/state/lym/lym-credentials _lym` in the records worktree. `lym sandbox lyt records <slug> _lym/<token file>` then has the untented host open that directory as the root and print lym's tokens to the tented caller.
- The same works for `~/.ssh`. `.lym` can be repointed too, limited to targets that hold `logs/`, `loom/` or `shed/`.
- `os.Root` guards only names below the root, so the smoke row for a link inside `_lym/` does not catch this. The result also breaks `PATTERN-tent-exits`' "none readable".
- Evidence: `go doc os.OpenRoot` ("It follows symbolic links in the directory name"); `internal/tenting/agentpolicy/grants.yaml`, grants `worktree` and `records` (`read, write`); `internal/lymdirs/dirs.go:29`.
- Fix: open the root at the hub directory, which no agent policy grants write on. Reach `<task>-weft/_lym` and `<task>-weft/.lym` from there by fixed names, refusing a root component that is a symbolic link, and never go through the code worktree's `.lym` link. Extend the smoke criterion with a replaced root.

**F3. BLOCKING, design, D3 (Writes list and Bound).** A tented caller now causes GitHub pushes, which `PATTERN-tent-exits` forbids, and the record declares no change to that entry.
- The pattern says writing to GitHub from a tent is "none but the host's `webster-reset` push".
- The child is untented, so `SpawnSync`'s tent check does not hold it back. `board upsert` and a default-layer `config --set` both start the detached board pusher, carrying caller text to the sandbox's origin.
- `loom resume` starts the pair's pusher, and `tender resume` spawns every covered pair's pusher.
- Evidence: `internal/boardengine/spawn.go:34-41`; `internal/configcli/hubwide.go`, `newHubCommit` and `startBoardPusher`; `internal/loomcli/resume.go:107-109`; `pattern/PATTERN-tent-exits.md`, "GitHub writes".
- Fix: state in D3's Bound that write rows push the sandbox's board and records to its own origin, and what bounds that. Declare the `PATTERN-tent-exits` change, or have the runner leave the pushes to the sandbox's dobby.

**F4. LOW, consistency, D3 Bound.** "No row writes a sandbox's … git, or Bolt files other than the board and config files" is false as worded.
- `drift defer` writes the task's drift records through the records guard.
- `tender pause <slug>` commits and pushes the run's batten record.
- A `--why` adds lines to the hub event record in Bolt.
- Evidence: `internal/driftengine/verbs.go:63-66`; `internal/tendercli/cli.go`, the `pauseCmd` Long text; `internal/hubevents/event.go`, `FileRel`.
- Fix: name run records and the event record in the Bound.

**F5. MEDIUM, design, D4 bullets 3 to 5.** The rules cover a classified key and paths under it, never an ancestor.
- `--unset` removes any key the file holds, mappings included.
- Counterexamples: `config loom --unset code` drops a set `code.fixer_fan` (Guard), and `config gate --unset farm` drops `farm.enabled` (Guard).
- Evidence: `internal/configengine/set.go:130-152`; `internal/loomengine/config.go`, `"code.fixer_fan": guard`; `internal/gateslot/config.go:325`.
- Fix: also refuse a write of any path that is an ancestor of a refused key.

**F6. MEDIUM, design, D4 Bound.** Cross-pair and Machine keys stay writable with no stated bound, though some weaken what D4's Guard rationale protects.
- `landing.finalize_fix_attempts`, `finalize_fix_max_lines` and `finalize_fix_review_rounds` "bound what the fixer lands on the parent unreviewed".
- `codex.sandbox_mode` is Machine.
- `shuttle.run_dir` picks where untented lym writes run files.
- Evidence: `internal/landingshed/config.go:220-223`; `internal/shuttleengine/codexengine/config.go:86`; `internal/shuttleengine/config.go:146`.
- Fix: refuse both categories, or admit only `CategoryNone`. The latter also closes F1.

**F7. LOW, design, D7.** The driver is not the only process the child leaves running.
- `loom resume` first starts the pair's pusher, and board and config writes start the board pusher. Both are detached with no `Env`, so they keep the foreign `LYM_STRAND_NAME` and the daemon's environment.
- The status strand restored through reed records the foreign name as its `Starter`.
- Evidence: `internal/runpusher/start.go:330-340`; `internal/boardengine/spawn.go:63-68`; `internal/reedengine/identity.go:125`.
- Fix: name the pushers in D7 and say that they keep the name and outlive the child.

**F8. LOW, consistency, Constraints, second fact.** "A session whose strand name carries a slug and no orch role is refused … on every board" omits the triage exemption. `refuseRunSettingsCaller` passes a triage strand and leaves its profile to the board's triage guard.
- Evidence: `internal/boardcli/runsettings.go`, `refuseRunSettingsCaller`, the `triageStrandSlug` branch.
- Fix: add the exemption to the fact.

**F9. LOW, design, D2.** "An orchestrator … refused" depends on how the role is matched. The broker's scope tests `name.Role == agentname.RoleOrch`, so `ly:<beam>:orch-2` places as a task strand, while `refuseRunSettingsCaller` uses `MatchesRole` and treats it as an orch.
- With a sandbox beam of the same slug, that caller could change `run_settings` there. I did not check whether a numbered orch is ever started.
- Evidence: `internal/strandbroker/decide.go`, `newCallerScope`; `internal/agentname/agentname.go:334`.
- Fix: say the role is matched with `MatchesRole`.

**Not verified:** config values are expanded through `envsource` markers (`internal/configengine/config.go:292`). I did not check whether a `--set` value holding a marker, read back with `config --resolved`, prints the daemon's environment.

**Tool calls** (4 of 6; no throwaway repository created)
1. Cross-pair, Machine and whole-entry key classifications: the manifest's category search covered only four categories.
2. `internal/yamlengine` set semantics: the context had no callee of a config write.
3. Anchor validation, `creelcli/spawn.go` and creel's line limits: one hop past `NamedWorktree` and D7's cap.
4. `on_land`, the push notifier and reed's `Starter`: board fields and spawned-process readers that the manifest lacks.

I also made a fifth and a sixth call, so the total is 6 of 6:

5. `internal/desktophook/config.go`, the gate template and `configengine.Unset`: to confirm the command-valued key and ancestor removal.
6. `internal/desktophook/window.go`: to confirm that the value runs through a shell, and where the credential directory is named.
