```yaml
lens: code-correctness
outcome: reported
```

I reviewed the code-correctness lens: for each function and branch the diff adds or changes, I traced one concrete input.

**Functions and branches, the case I ran, and the verdict**

- `tenting.Unwrap`, empty line `""`: `cutQuoted("")` answers false, so it returns `"", false`. Correct.
- `tenting.Unwrap`, a line in the `WithEnv` shape `TENTER_CONFIG_DIR='/p' '/t' run --set 'a=b' -- 'sh' -c 'x'; exit`: answers `x; exit`, true. Correct.
- `tenting.Unwrap`, a line in the `LineWithEnv` shape (`-- 'env' N="$N" 'sh' -c …`): the `-- 'sh' -c` prefix check fails, so the line comes back unchanged, false. No pane line is written in that shape (only exec callers use `LineWithEnv`). Correct for every stored shape.
- `tenting.Unwrap`, a hostile line whose inner word is followed straight by text (`'t' run -- 'sh' -c 'a' x`): answers `a x`. The original passed `x` to the inner shell as `$0`, so the behaviour differs, but everything still runs inside the new tent. Correct for confinement.
- `tenting.Unwrap`, a line whose quoted inner word was cut short by the revival filter (`… -c 'claude --resume '\''s1'\''`): `cutQuoted` finds no closing quote, so the line comes back unchanged, false. Unwrap itself behaves as specified, but see finding 1.
- `cutQuoted` / `skipQuoted`, the words `'a'\''b'`, `\'` and `'unclosed`: they answer `a'b`, `'` and not-ok. Correct.
- `revivalLine`, switch off with a wrapped line: answers the unwrapped line. Correct.
- `revivalLine`, switch on with no tenter: logs at Warn and answers the unwrapped line, matching a fresh launch. Correct.
- `revivalLine`, switch on, tenter found, `ForAgent` fails: returns the error and no line. Correct.
- `revivalLine`, switch on, check start refused: returns the error with the approve way forward. The error is reported correctly, but it is a problem in `Resume` (finding 2).
- `revivalLine`, an empty line `""` or a lone `exit` with the switch on: it still resolves `ForAgent` and runs a real check start before `lineInTenter` returns the line unchanged. A refusal therefore fails the revival of a strand that starts nothing (folded into finding 2).
- `revivalLine` with a wrapped line plus `; : &gt; m; 'lym' reed remove …; exit`: answers the wrap of `inner; : &gt; m; 'lym' reed remove …` followed by `; exit`. Correct.
- `RevivalWrap`, shuttle config fails to load: answers the `loadTentingConfig` error with a way forward. Correct.
- `loadTentingConfig`: the error text is the same as before the refactor. Correct.
- `tenterSeams.look`, `find` nil and not nil: answers `tenting.Look()` or `find()`. Correct.
- `Engine.revivalCmd` / `SetRevival(nil, nil)`: answers the stored line. Correct.
- `Engine.revivalCmd`, the wrap errors: answers `"", "rebuild the replayed line of strand &lt;guid&gt;: …"`. Correct.
- `Engine.revivalCmd`, filter then wrap on a tented orch line with `--remote-control` while `orch.remote_control` is off: answers a broken line (finding 1).
- `launchRevivedLocked`, the wrap errors on the `AddStrandUnless` relaunch: returns before any pane exists, and the op-lock callback persists nothing. Correct.
- `launchRevivedLocked`, the wrap errors inside `Resume`: strands launched earlier stay persisted, every later strand is skipped, and so is the final layout apply. The state is consistent, but see finding 2.

**Findings**

1. **MEDIUM, design.** `internal/reedengine/lock.go:99-108` (`revivalCmd`): the filter runs on the stored line while it is still wrapped and quoted, and only then does the wrap unwrap it.
   - The orch is launched through shuttle (`internal/orchcli/start.go:225-247`), so its stored line is a tenter wrap. Its inner line ends with ` --remote-control 'name'` (`claudeengine/command.go:382`, `:692`), quoted as `'\''name'\'''`.
   - The `remoteControlArgument` regex (`internal/orchengine/revival.go:14`) then also eats the closing quote of `sh -c`. A Python check with the same pattern turned `'/opt/bin/tenter' run -- 'sh' -c 'claude --resume '\''s1'\'' --remote-control '\''orch-x'\'''` into `… -c 'claude --resume '\''s1'\''`.
   - `Unwrap` then sees no closed inner word and returns the line unchanged. `lineInTenter` wraps the old wrap inside a new one: tenter inside tenter, and an inner shell that fails on the unclosed quote. The orch does not come back.
   - Before the change, the outer shell hung waiting for the closing quote instead, so neither version escapes the tent. But the new order, filter then wrap, keeps the defect even though `revivalLine` now holds the unwrapped line.
   - Fix: apply the filter to the unwrapped inner line, after the wrap removes the stored wrap and before it wraps again.

2. **MEDIUM, design.** `internal/reedengine/lifecycle.go:838-840` together with `internal/shuttleengine/tenter.go:156` (`revivalLine`): any deterministic wrap error fails the first strand `Resume` tries and aborts every strand after it.
   - Deterministic errors are a check start tenter refuses (an unapproved `_tenter/` config), a `shuttle.yaml` that does not load, or a `ForAgent` failure.
   - The aborted strands include the ones a fresh launch never ran in tenter: the status strand, the runs strand, plain shells and empty lines. The check start runs before `lineInTenter`'s no-op test, so even `""` or a lone `exit` is refused.
   - Every later resume fails at the same strand. Before the change, the other strands still came back.
   - Fix: skip the check for a line that starts nothing (`""` or `exit`). Report a wrap error per strand rather than aborting the whole loop, or settle explicitly that aborting is intended.

**Outside my lens (one sentence):** `EnsureSession` relaunches no strand (`Revive` "starts no strand"), so the `SetRevival` that `areacli`'s `bootSession` installs never runs. That is for the affected-set or scope lens.

**Tool calls**

1. Read the `Resume` loop at `internal/reedengine/lifecycle.go:790-870`, grepped `EnsureSession` for strand launches, and grepped `strandAddSpec`'s `Cmd` fields. My context lacked the loop's error handling and the stored line's source.

I created no throwaway repositories.
