```yaml
lens: bound-breaker
outcome: reported
```

Task: bound-breaker lens on the `script-entries` discussion record. I attacked its bounds, guards, ordering promises and claims about existing code.

**Claims attacked**

Broken:
1. D2: "Every agent session, the hub's orch included, is refused a write of this module", by the existing guard. See F1.
2. Constraints: `tools/deploy`'s dirty-tree refusal is prevented by step 3 of D4. See F2.
3. D4 "The shell ends when the runner dies", D5's end of the leftover group, and D10 "ends the runner and its script through `internal/runproc`". All fail on Windows. See F3.
4. D6: an `operator_release` script is released only by the operator, bounded by the strand name. See F4.
5. D5: "The wait for the re-exec always ends". See F5.
6. D10: stop ends the runner. This fails from another machine. See F6.

Held:
- **D4 lock order:** in code, only `Land` takes the land lock, and `hibernatecli/deps.go` only probes it. The pusher's parent reset makes one attempt and returns an error, so step 4 runs out at 10 minutes and does not hang.
- **D4, hub pull waits for the parent lock:** `fabriccli/hubpull.go` takes it through `acquireBranchLock`. The catch-up only probes it (`originreconcilemoves.go:392-397`), so a small race remains, and the second HEAD read catches a move there.
- **D4 bound of 40 minutes plus `timeout_min`:** the four limits add up. Only the kill grace comes on top.
- **D4, a hub pause frees both locks:** `Waiter.Paused` removes the ticket.
- **D4, adopt's deploy step meets a running action only after a round trip of the prime:** a hand-over also ends the runner, because `subjectPassSpared` does not list its role (`runproc/end.go:138-140`). That agrees with D5.
- **D5, run-id check and the one-minute claim limit:** a runner that claims late finds the entry no longer `running` at step 5 and ends.
- **D5, killing a recorded group after its leader died:** `killTreePlatform` refuses a group whose leader pid was reused with another start time (`proc/tied_linux.go:70-74`).
- **D7, waiting tasks can still start:** overlapping `touches` gate no start in `dobbyengine`, so a held run does not block them that way.
- **D7, a hold written after the last read does not stop the landing:** the record states this, and it also covers the retries of `mergeOnGitHub`.
- **Constraints, a dead owner's lock is granted on:** true in `parentlock`.
- **Constraints, the release gate never takes the parent lock:** I found nothing against it.

Not settled: whether an older lym that rewrites the board keeps the fields `script` and `holds`. I had no call left to check it.

**Findings**

**F1 — MEDIUM, design.** Location: `decision-record.md:65-66` (D2)
- **Summary:** the guard D2 names covers only `--set` and `--unset`, so an orch can write the `action` module through the other write paths.
- **Counterexample:** the hub's orch runs `lym config action` with an `EDITOR` that rewrites the file. That path passes only `refuseHubWrite`, which lets the orch's slug-free name through. The orch can then turn `operator_release` off.
- **Evidence:** `internal/configcli/configcli.go:563` is the only call of `refuseAgentTrustedLoginsWrite`. The other paths call `refuseHubWrite` at `configcli.go:149,154,271,276` and `preset.go:105`.
- **Fix:** say in D2 that the refusal stands on every write path of the module, the editor and reconcile included, for example inside `hubWriteRefusal`. Add the editor path to the D2 acceptance row, and correct the note at line 334.

**F2 — MEDIUM, design.** Location: `decision-record.md:278` (Constraints), with step 3 at line 105
- **Summary:** step 3 waits only for clean tracked files, but `tools/deploy` also refuses on untracked ones.
- **Counterexample:** a stray, unignored file in the prime passes step 3. The deploy then exits non-zero, the action settles as `failed`, and every held or waiting task stays put until someone releases it again.
- **Evidence:** `tools/deploy/main.go:227-229`: `dirtyError` refuses "any change git reports" in the porcelain output.
- **Fix:** correct the constraint to say that step 3 prevents only tracked changes. Then either accept the failure explicitly or have step 3 wait for an empty `git status --porcelain`.

**F3 — MEDIUM, design.** Location: `decision-record.md:243` (D10), with lines 110 and 148
- **Summary:** on Windows `runproc` signals nothing, so stop ends neither the runner nor the script, and yet the dobby settles the action as `failed`.
- **Counterexample:** on a Windows prime, `lym action stop` writes the mark and the end does nothing. The dobby settles "stopped by" while the script runs on and holds both locks. If the runner dies instead, `tieToParent` does nothing there, so the shell outlives it unless the runner holds a kill-on-close job, which the record never asks for.
- **Evidence:** `internal/runproc/end.go:66,244,305,357`; `internal/runproc/doc.go:84`; `internal/verifyrun/tie_other.go:9-10`.
- **Fix:** have the runner hold a named kill-on-close job (`proc.HoldNamedJob`) that stop ends with `TerminateNamedJob`, or state that stop is refused on Windows. In both cases settle a stop mark only once the runner is gone.

**F4 — MEDIUM, design.** Location: `decision-record.md:183` (D6 Bound), with line 109
- **Summary:** the action's own script runs with no strand name, so to the board and the config guard it is the operator. Neither D2 nor D6 states this.
- **Counterexample:** an agent lands a change to a tracked script that a harmless action runs, one without `operator_release`. An orch releases that action. The script calls the board's release verb on the deploy action, and that release gets the operator's stamp. It could write the `action` config the same way. D1's bound mentions only that a tracked script changes with a landing.
- **Evidence:** D4 step 7. The existing `landing.deploy` command has the same property: `internal/battencli/land.go:308-312` strips the strand name.
- **Fix:** either run the script with a marker that the release check and the config guard refuse, or state in the bounds of D2 and D6 that every configured script and `landing.deploy` passes as the operator.

**F5 — LOW, design.** Location: `decision-record.md:163` (D5 Rationale)
- **Summary:** "always ends" is argued only from waiting runs, but the re-exec needs a moment with nothing in flight, and the code gives that no upper bound.
- **Counterexample:** a `Land` pass in its 30-minute deploy, or a teardown, is in flight at the install. After 4 minutes passes start again, and on a busy hub they can overlap without a gap. The action then stays `running`, and its held and waiting tasks stay blocked. No line reports this, since D8 has none for it.
- **Evidence:** `internal/dobbyengine/passpanic.go:188-190`; `internal/dobbyengine/reexechold.go:13-24`.
- **Fix:** drop "always", and state a bound after which the dobby settles with D5's existing "needs a restart" report.

**F6 — LOW, design.** Location: `decision-record.md:243-246` (D10)
- **Summary:** the stop verb has no answer for an action that runs on another machine.
- **Counterexample:** the board is shared, but the run directory and process records are local `.lym` scratch. An operator on a second machine sees `running` and runs stop. The mark lands in a directory that the prime's dobby never reads, and nothing ends.
- **Evidence:** D3 line 84 (the machine is written on the entry) and D5 line 135 (the record is in local scratch).
- **Fix:** have the verb refuse when the entry's machine is not this one, and name that machine.

**Tool calls**

1. Read `decision-record.md`: compaction had left only a summary, and I needed its wording and line numbers.
2. Grep and read of the parent reset, the shell tie, land lock users and board status writers: my context had only summaries, without the full caller lists.
3. Grep and read of the config guard's call sites, the outline of `tools/deploy` and parent lock callers: I needed exact lines for F1 and F2.
4. Read of `touches` in the start rules, `normalizeTask`, the hand-over and `KillTree`: one hop beyond the manifest, for D7's start claim and D5's group kill.
5. Read of prime lock takers, prime pulls, the re-exec gate and the Windows branches of `runproc`: needed for F3 and F5.
6. Read of the catch-up's prime move, `PullHub`'s lock, `EndSubject`'s spared roles, the replay and the preset write: these settled the held claims on hub pull and hand-over.

I created no throwaway repository and changed no file.
