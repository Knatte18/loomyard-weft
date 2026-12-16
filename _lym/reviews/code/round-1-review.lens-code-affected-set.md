```yaml
lens: code-affected-set
outcome: reported
```

Lens: code-affected-set — what the diff's changes force outside the lines they touch.

**Per change, the set found:**
- **`PATTERN-gate-farm` declared change:** the rule text in `pattern/PATTERN-gate-farm.md` matches the declared text word for word, and the clauses below it were updated to match. Covered.
- **Other `pattern/` edits:**
  - `PATTERN-cli-cobra`, `PATTERN-daemon-wakeups`, `PATTERN-lym-files` and `PATTERN-lym-release` carry the new packages and files. `cmd/lym/daemonwakeups_test.go` lists `farmserve/link.go`.
  - `PATTERN-test-isolation.md:193,197` still says "or its start script". The F2 ruling leaves that entry unchanged, so this is not a finding.
  - `PATTERN-lym-release` now documents that the peer setup script installs the operator's `lym` over a signed release. The decision record's D5 asks for that install, so I take it as intended.
- **Removed or renamed symbols** (`renderStartScript`, `farmStartScriptPath`, `renderPackagesProbe`, `lackingPackages` in `gatecli`, `sshPublicKey`, `machineSetupKeys`, `State.ForwardDestination`, `farmlisten.ForwardReadyLine`, `Options.Peer` and `Options.Forward`): no leftover callers or docs in `internal`, `cmd`, `docs`, `pattern` or `contracts`. The remaining "start script" hits sit in frozen-contract text, in `pairing_test.go:152`, or in `docs/research` reports, which record past measurements. Covered.
- **`ProtocolVersion` 15 to 16:** no stale reference to 15 anywhere. Covered.
- **Docs:** `docs/gate-farm.md` and `docs/overview.md` are in the diff and describe the entry, the peer setup script and the own-user relay. No stale `authorized_keys` or setup-script claims found in them. Covered.
- **Peer record, setup script and forward claims:** `lymdirs` constants and its `doc.go` are updated, and `pattern/PATTERN-lym-files.md` names the new files. One literal gap is in the first finding below.
- **Config-key names in messages:** the new refusals in `peercli/link.go` and `gatecli` render keys through the `gateslot` key-name helpers. `FarmEnabledKeyName` was added for this. Covered.
- **Commit messages:** no `Pattern-Departure` trailer appears and none is needed. Card 3 has a loosened-check gap, which is the second finding.

**Findings:**

1. **LOW, consistency** — `internal/peercli/cli.go:82` and `cmd/lym/farmownuser.go:149`
   - The operator's `~/.ssh/authorized_keys` and `~/.ssh/config` paths are built from the literals `".ssh"`, `"authorized_keys"` and `"config"`. No `lymdirs` name exists for them.
   - `PATTERN-lym-files` says a file's name comes only from `lymdirs`. These are the operator's own non-lym files, so the rule may not reach them, but the new `lym` code now reads and writes them.
   - The check for "named only by `lymdirs`" greps these literals in `internal` and `cmd`. The first hit is `cli.go:82`.
   - Fix: add `lymdirs` names for these files and use them in both places. Alternatively, record in `PATTERN-lym-files` that the operator's own ssh files are outside the rule.

2. **LOW, consistency** — commit `9c263e931` (card 3, package-probe-word), `internal/gatecli/farm_test.go` (diff part 2)
   - `TestLackingPackages` was removed with no `Loosened-Check:` trailer. Its commit message has none, and only cards 4 and 5 carry trailers.
   - Its cases covered a name provided by an installed package, a `config-files` status counted as lacking, and no output.
   - The replacement is one entry-integration row in `entry_integration_linux_test.go`, asking for `jq git-core tmux gcc` against the `testdata/dpkg/neve-status` recording. I could not see that recording, so I could not confirm it pins the `config-files` and not-installed states.
   - Fix: add a `Loosened-Check` trailer naming the move, or add the two missing cases as rows against the recording. Unverified: whether the recording already holds those states.

**Tool calls:**
1. `git grep` for removed or renamed symbols and "start script" across `internal`, `cmd`, `docs`, `pattern` and `contracts`. The first attempt failed on the pathspec and was rerun. The repository outside the diff was not in my context.
2. `git grep` for `authorized_keys` and `gate farm pair` in the docs and `pattern` files, to check for stale claims.
3. `git grep` for protocol 15 references, quoted `.ssh` and `authorized_keys` literals, and `lymdirs` names for them. None of these were in my context.

No throwaway repositories created.
