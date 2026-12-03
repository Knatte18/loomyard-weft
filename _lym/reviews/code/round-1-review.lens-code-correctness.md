```yaml
lens: code-correctness
outcome: reported
```

Lens: code-correctness — each function/branch the diff adds or changes, the case run, verdict.

**Per function / branch**

- `internal/shellguard/rows.go:306` `computedRmPattern` — ran the rendered hook from the settings golden against JSON payloads (handler probe in context).
  - `rm -f a b && echo $HOME`, `ls $D; rm -f a`, `rm 'a$b'` → pass: correct.
  - `rm -f "$D/x"`, `rm $(cat list)`, `` rm `cat list` ``, `rm "$(cat list)"`, `rm -rf ${D}/x`, `sudo rm -rf $D`, `if true; then rm $x; fi`, `rm a $@`, `rm a; rm $x`, `rm 'a' $b`, `rm "a'b" $x`, `bash -c 'rm -rf $d'`, `bash -c 'rm -rf "$d/x"'`, `bash -c "rm -rf $d"` → deny: correct.
  - `rm a \<newline>$x`, `rm "it's $x"`, `rm "a;$x"`, `rm "a|$x"`, `rm "a&$x"`, `bash -c "rm \"$x\""` → pass: WRONG (expansion is among rm's own arguments).
  - `rm a\$b`, `rm a # $x` → deny: false denies, unchanged from the old pattern (not new).
- `watcher.go` `startReload` entering at `ReloadStepPlugins` — clear cycle and compaction both queue reload-plugins first; `ReloadSkipsSkills` kept: correct.
- `watcher.go` `tickResuming` plugins typed / plugins timeout — next is skills, or pointer when `ReloadSkipsSkills`: correct.
- `watcher.go` `reloadStep` with `ReloadStep=-3`, `Pending=nil` — reads plugins, `typeReloadStep` queues reload-plugins: correct.
- `watcher.go` `reloadStep` with `ReloadStep=-3` and `Pending` holding a color inject (an older binary persists pending first): WRONG — see finding 2.
- `watcher.go` `initCursor`/`resetForOtherStrand` with colour fields removed — cursor and stale-Stuck logic unchanged; no bind queueing: correct.
- `state.go` — a state file holding `color_strand`/`color_launched_at`: unknown keys ignored on read and dropped on next save (PATTERN-tolerant-records allows): correct.
- `creelengine/command.go` `validate` with `Name: "color"` — unknown-command refusal, message lists the set without color: correct.
- `creelcli/delivery.go` `runSessionCommand` with a journalled `color` — returns `creel: unknown command`; `typeInject` default branch reports a send error, journals a sending record, requeues; repeats each idle until the 10-minute TTL expires it. Behaviour matches the summary; head-of-queue effect, see finding 4.
- `creelengine` journal fold of a carried `color` inject — fold does not validate; it is carried, then expires: correct.
- `peer_linux.go` `readPeer` — ENOPROTOOPT → pidfd -1, reaped false, `gone` false: correct. EINVAL/ESRCH → reaped true, `gone` true → exited-before refusal: correct. Credential error with no pidfd error closes the pidfd: correct. Other pidfd error returned: correct. Residual: EINVAL is read as "reaped" without excluding other causes; on a unix socket it has no other plausible source — not a finding.
- `shuttleengine/run.go` `launch` / `loadSkillsThenPrompt` — no prompt line: returns with nothing typed: correct. Skills with missing: retry turn runs only with no error and no death: correct, same order minus colour. No skills: prompt alone delivered: correct.
- `accountrelaunch.go` `relaunchUnderAccount` — call-site updated: correct.
- `orchcli/start.go` `orchSpec` — `ColorByCaller` removed, `Segment` kept: correct.

**Findings**

1. **MEDIUM | design | `internal/shellguard/rows.go:306-308` (`computedRmPattern`)** — The scan misses an expansion among rm's own arguments after a backslash-newline continuation (`\\[^n]` refuses the JSON `\\\n`), inside a double-quoted argument that also holds `'`, `;`, `|` or `&`, and after an escaped quote inside a double-quoted `-c` script; all of these the old pattern denied, and each now reaches Claude Code's static-target dialog that stalls an unwatched run. Evidence: probe of the hook rendered in `internal/shuttleengine/claudeengine/testdata/settings-golden.json` (pass on those commands). The row comment at rows.go:903-905 names none of these misses, and the summary claims "An expansion among rm's own arguments, quoted or not, is still denied", listing only `rm "a;$x"`. Fix direction: let a double-quoted string's open prefix precede the expansion, and accept a JSON `\\\n` continuation as a scan unit.

2. **MEDIUM | design | `internal/orchengine/watcher.go:1286` `reloadStep` / `state.go:64` `removedColorReloadStep`** — The compatibility mapping keeps the older binary's `Pending` and `ReloadTypedAt`. (a) `Pending.ID==0` (crash between persist and queue): `recoverPending` resends `CreelStep{Command:"color"}`, which creel's `InjectCommand` refuses ("unknown command"), so `creelFailed` holds the cycle stuck and retries every tick until `HandoffTimeout`. (b) `Pending.ID!=0` with a queued color inject: the new daemon never delivers it; the plugins step is skipped at timeout (default 600s, equal to the inject TTL), so reload-plugins is never queued. (c) the color inject already injected: `stepOutcome` reports typed, so the plugins step advances without reload-plugins ever being sent. In every case with a pending colour step, the summary's "such a reload still runs its plugins and skills steps" is false. Evidence: watcher.go `recoverPending`, `sendStep`, `stepOutcome:748-775`, `tickResuming` timeout branch. Fix direction: when `ReloadStep` holds the removed value, normalise it to `ReloadStepPlugins` with `ReloadTypedAt` zeroed and `Pending` cleared, so the plugins step queues fresh.

3. **BLOCKING | design | `internal/loomcli/integration_driverbootstrap_test.go:51-70`** — (stale dependency on the removed typed colour; affected-set may also report) The stub's `IFS= read -r line` waits for the `/color` line shuttle no longer types; the report is never written and `TestIntegrationDriverBootstrap_ReturnsWithoutWaitingOnTheDriver` now fails deterministically. Evidence: tier-2 run "no single drive-report-*.md file appeared … within 10s", log `_bolt/.lym/gate/runs/20261203T141503Z-tier2-4107026.log`.

4. **LOW | design | `internal/creelengine/deliver.go:415-437` `typeInject` (via `creelcli/delivery.go:196`)** — A journalled pre-upgrade `color` inject is refused on every idle probe: each attempt journals a sending record, reports a send error, and requeues at the head of the orch's queue, so the orch's later injects wait behind it for up to the 10-minute TTL. Settling an unknown command as expired instead of requeueing would drop it at once.

Tool calls:
1. `peer_linux.go:25-60` and `server.go:295-315` — the full `readPeer` body and `gone`'s caller; context held only diff hunks.

No throwaway repositories created.
