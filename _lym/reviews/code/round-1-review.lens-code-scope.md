```yaml
lens: code-scope
outcome: reported
```

Task: trace each change in `42dbd22ee..HEAD` to a decision of the record, and each decision to the changes that build it.

**Changes → decisions**

| Change | Traces to |
|---|---|
| `internal/lymdirs` farm constants and package doc | Constraints path list (D1, D2), card 1 |
| `runproc` `RoleFarmListener`, spared by the subject pass, test row, merge resolution | Constraints (listener registers), card 2 |
| `gate.farm.enabled` and `gate.farm.listen`, listen validation, template, docs, `configreg` row, machine-key example | D6, card 3 |
| Child, watchdog, memory guard, process cap, cap lines, `RunCommand`, prebuild, stray check moved to `internal/gaterun`; `gatecli` retargets, tests and doc moves | D1, cards 4–6 |
| `gateslot.RoleClause`, `gatecli` constant aliases | forced by the move, card 5 |
| `daemonwakeups_test` and `PATTERN-daemon-wakeups` path updates and three new entries | forced; Constraints (wakeups) |
| Executor seam and its test | D1, card 7 |
| `internal/farmwire` messages, proofs, frames, heartbeat, mux | D3, D5, D7 frozen clause, cards 8–9 |
| `testOnlyCodeAllowed` entry and widened comment | forced by `Mux.Register`, card 9 |
| `selfexec.FarmBinary` | D1, Constraints, card 10 |
| `internal/farmserve`, including the hub-name check and dial timeout | D2, D3, D6 slot count, card 11 |
| `cmd/lymfarm` | D1, D2, card 12 |
| `lymbin` farm build, install and start; `PATTERN-test-isolation` and its overview line | added entry of 2026-11-30, declared change, card 12 |
| `internal/farmlisten` | D1, D3, D5, D6, card 13 |
| `tools/deploy` builds `lymfarm` first | D1, card 14 |
| `lym gate farm`, `listen`, hidden `--candidate`, `farm` object in `lym gate status`, `docs/overview.md` verbs | D1, D2 seam, D6, card 15 |
| `lym gate farm pair` | D2, D6, card 16 |
| `PATTERN-cli-cobra` | declared change, card 17 |
| Landlock probe uses `lymtemp` (`51ef125dc`) | **none** |

**Decisions → changes**

| Decision | Built by |
|---|---|
| D1 (this part's clauses) | `gaterun` move, executor seam, `cmd/lymfarm`, `farmwire`, `farmserve`, `farmlisten`, `gate farm`, deploy, `selfexec` |
| D2 (this part's clauses) | `pair`, start script, install program, token, kept binary, candidate seam, server lock |
| D3 (all but the 8 MiB buffer) | `farmwire`, `farmserve` dial loop, `farmlisten` |
| D5 | `farmwire` proofs, MAC and sequence check; failed-proof logging in `farmserve` and `farmlisten` |
| D6 (this part's clauses) | gate keys, `pair`'s address pick, bind cause, slot count in `Hello` |
| D21 | no diff; the board note `septim-farm-trial` exists and lists every item D21 names |
| Added: Septim recordings | none in this part; they serve D9 and D11, which the Takes line leaves to later parts |
| Added: Septim runs Ubuntu 26.04 | none in this part, for the same reason |
| Added: `lymbin` widens to `lymfarm` | `lymbin` farm functions and `PATTERN-test-isolation`. `internal/testkit/doc.go` and the enforcement test are unchanged; their existing wording already admits the widened bound, as card 12 says |

No decision of this part is left unbuilt.

**Findings**

1. **LOW, class `scope`**, `docs/research/platform/landlock-resolve-unix-probe/main.go:92`. Commit `51ef125dc` moves the probe's temp directory to `lymtemp.MkdirTemp` and `lymtemp.Remove`. No decision or card asks for it, no traced change forces it, and no trailer explains it.
   - Evidence: diff piece `005-docs-research-platform-landlock-resolve-unix-probe.diff`, and the commit message of `51ef125dc`, which cites only the temp-root invariant.
   - The change repairs a `PATTERN-lym-files` temp-root violation in a file the diff otherwise leaves alone. Reverting it would restore the violation, so keeping it and having the parent accept it is the sensible disposition.

Outside my lens, noted only: the new `docs/overview.md` line for `internal/gaterun` names only the tied child and low-priority commands, not the guards, prebuild and stray check the package now holds.

**Tool calls**
1. `grep` of `internal/testkit/doc.go` and `enforcement_test.go`: the manifest held only part of the enforcement test and no `doc.go` text, and I needed it to settle the added entry's two named edits.
