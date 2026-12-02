```yaml
lens: board-scope
outcome: reported
```

Task: check the record against the board through the board-scope lens: entry goal points, touching entries, peers and decision notes.

**Findings**

1. MEDIUM (class: design), D9 against D11/D13. The record contradicts itself on whether a task worktree's own row still pins its account.
   - The entry says "a task worktree's own row, set with `lym claude account set`, wins over both".
   - D13 keeps `lym claude account set` in a task worktree with its current meaning, which is writing the row.
   - D9 says the row "records the latest pick … for display".
   - D11's lookup order starts at the entry's `account` field and never names the worktree row.
   - Under the record as written, a row set by hand is either overwritten by the next per-session pick or ignored. That breaks an entry goal point.
   - Fix: state that a row set by hand is a pin that wins over the chain lookup, and that D9's display-only row is the one an `auto` pick writes.

2. MEDIUM (class: scope), D7/D8. The entry asks for use rates "per session and per kind of session (row, agent role, model)". D7 records the model as a flag, but D8 computes rates per kind only, where kind means row or role. The model is never part of the rate key, so that goal point is only partly met.
   - Fix: key rates by kind and model, or say the model is folded into kind and why.

3. MEDIUM (class: scope), Auto-mode assumptions and D8. The `account-five-hour-pacing` part of the entry says "Whether pacing is on, and the rolling window's length, are config keys beside the accounts' usage thresholds."
   - The record makes the target, the rate span and the cold count named constants, and pacing has no off switch.
   - The operator's later decision (2026-12-02) dropped the thresholds but did not drop these keys.
   - The record leaves out an entry goal point, and its only justification is that "a per-hub key cannot hold a machine-wide value".
   - Fix: add the keys, for example as Machine keys in the machine-wide registry record that D2 already writes, or record why not as a question for the run's parent.

4. LOW (class: consistency), D2/D3 against the entry's Idea. The Idea maps each letter "to a number of `claude.registered_accounts`". The record retires that key in favour of a machine-wide registry.
   - This is a departure from the Idea, not from an operator decision, and the support log gives the reason.
   - The Decisions do not say they depart from the entry's Idea. A reviewer might read it as unannounced.
   - Fix: one clause in D2's Rationale.

5. LOW (class: design), D1 against T7 `config-version-skew`. T7 is a draft task meant to make an older running build survive config written by a newer build.
   - D1's walk rewrites numbers to letters in tracked beam.yaml files, `run_settings` and entries' `account` fields. An older build then refuses the letters, which is the skew T7 is about.
   - Open risks already names this, but T7 is not named.
   - Fix: name T7 in that Open risks line, so the parent can order the two or accept the skew.

**Entry goal points**
- `claude-accounts-named-no-default`: met.
  - No `default` (D1), letters over numbers (D3), the login verb and the prompt when no account is given (D4), launchers (D5), `lym claude run` (D4), `account show` naming letter and number (D15).
- `account-threshold-spreads-load`: partly met (findings 2 and 3).
  - Met: machine-wide readings (D6), forecast (D8), pacing (D10), the week that resets first is spent first (D9), only a real limit closes an account (D10).
- `account-five-hour-pacing`: partly met (findings 1 and 3).
  - Met: pick per session (D9), resume and fork keep their account (D9), new starts wait while runs in flight go on (D10), a session leaves an over-pace account at the row boundary (D9).
- `task-account-not-inherited`: partly met (finding 1). The two settings and their inheritance are met (D11); a task row winning over both is not.
- `orch-follows-beam-account`: met (D12, D13). `lym beam create` resolving the account first is met (D12).
- `board-shows-picked-account`: met (D14).
- `account-quota-in-overview`: met (D15). A window the plan lacks is named absent and a stale reading is marked.

**Entries, peers and parent commits checked**
- F2 `account-number-same-login`: no conflict. Its organizationUuid idea is explicitly out of scope. Its operator decision (machine-specific settings stay on the machine, no login data committed) holds: the letter map is in the machine layer.
- P2 `claude-accounts` (project, empty body): no conflict.
- T7 `config-version-skew`: see finding 5.
- E16 `usage-limit-recording`, F7 `project-lanes` (dobby start gating): no conflict yet.
- Peers:
  - `darn-asks-parent-deferred-428132`: none.
  - `codex-file-copies-claude-md`: none. It only shares `internal/heddleengine` with the glossary edit, which is a text-only overlap.
  - `fabric-tests-locks`: none.
- `lym loom peers` lists no parent commits.

**Decision notes**: `lym board list` shows no `Decision for claude-accounts-design:` note, and the record has no `Added after Discussion` entries.

**Tool calls**
- `lym board get config-version-skew`: my context had only T7's title in the board list, and I needed its body to judge the overlap with D1's rename.
