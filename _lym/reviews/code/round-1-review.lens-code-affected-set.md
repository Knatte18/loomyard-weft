```yaml
lens: code-affected-set
outcome: reported
```

Task: code-affected-set lens. For each surface the diff changes, I looked for what calls, reads or asserts it and checked whether the diff updates it.

**Per-change set**

- **`runproc.QuitRecord` and `proc.QuitProcess`** (new exported symbols and a new way to signal a registered process)
  - Callers: `runpusher/holder.go:154` is the only one. Covered.
  - `runproc/doc.go:33,59-62,67`: updated, but now says "signalled" where pattern says "ended" (F3).
  - `runproc/end.go` file header: covered.
  - `pattern/PATTERN-child-processes.md` Rule at :34/:37: QuitRecord added. Covered.
  - Same file, bullet :45 ("alone end the processes an owner holds"): not updated (F2).
  - Same file, Enforcement :61-62: not updated (F2).
  - Same file, new bullet :52-53: its claim about `EndRecord` is wrong (F1).
  - `PATTERN.md:65` one-liner ("end only via `internal/runproc`"): still true. Covered.
  - `proc/doc.go:30-31`, the Windows note on the signal senders: QuitProcess not mentioned (F4).
  - runproc tests: none added, so `end_test.go` `TestEnd` has no QuitRecord rows (F2 Enforcement claim).
- **`Deps.EndHolder` signature, `(bool, error)` → `(bool, string, error)`**
  - Callers: `run.go:173` `NewDeps`, `holder.go:258` `lockOrTakeOver`, and the `run_test.go:138` fake. All covered.
  - Other `NewDeps` users only consume deps: `loomcli/pusher.go:208`, `beamcli/dobbydeps.go:325`. Covered.
- **`spawnRequest.Stderr` field and `spawnPusher` stderr wiring**
  - `pusherRequest` (start.go:302) and the `start_test.go` expectation: covered.
  - The `start` fake path: covered.
- **New files in `.lym/pusher/`: `&lt;target&gt;.stderr` and `&lt;target&gt;.stalled.stderr`**
  - The `lymdirs/dirs.go` `PusherDirName` doc is updated. Covered.
  - Naming follows the `holderSuffix` precedent, inside the directory `lymdirs` names, so it fits `PATTERN-lym-files`. Covered.
  - No other reader of these files exists (grep).
- **The takeover log line gains a `stacks` attribute**
  - Its only occurrence is `holder.go:265`. No test, stencil or doc parses it (grep). Covered.
- **Holder empties the stderr file on lock; takeover sends SIGQUIT and copies the file**
  - `runpusher/doc.go:19-23`: covered.
  - `pattern/PATTERN-pair-remote.md:27`: covered.
  - `PATTERN.md:33` one-liner: needs no change.
- **Commit messages**
  - `de435a2` carries `Root-Cause:` naming the missing capture, which the diff removes. Covered.
  - No `Pattern-Departure:` or `Loosened-Check:` trailers in the range; none needed.
- **Declared PATTERN changes**: the directive declares none, so nothing is required to land.

**Findings**

- **F1 — MEDIUM, consistency.** `pattern/PATTERN-child-processes.md:53` (and `runproc/doc.go:62`, `runproc/end.go` QuitRecord doc "left for EndRecord")
  - Claim: after `QuitRecord`, `EndRecord` "then ends what is left".
  - Evidence that it is wrong: when the holder exits on SIGQUIT within the grace, its record is pruned by the next list (`runproc/record.go:236-240`, `!present` → remove). `EndRecord` is filtered by `endsOnlyPID(pid)`, finds no record and ends nothing. The holder's process group (it is a group leader by `Setsid`, `proc_linux.go:356`) is therefore never signalled.
  - So the rule text and the package doc describe a cleanup that does not happen. The code defect itself is the correctness lens's; this finding is the docs that state it.
- **F2 — LOW, consistency.** `pattern/PATTERN-child-processes.md:45` and `:61-62`
  - The Rule line now lists `QuitRecord` among the only routes.
  - The bullet "`End`, `EndSparing`, `EndRole`, `EndRecord` and `EndSubject` alone end the processes an owner holds" and the Enforcement list "each end goes through `End` … or `EndSubject`" still leave it out.
  - Enforcement also says "`internal/runproc`'s tests pin the … end sequence", yet no runproc test covers `QuitRecord` (`end_test.go` holds only `TestEnd` and `TestEndSubject…`, and the diff does not touch it).
- **F3 — LOW, consistency.** `runproc/doc.go:57` vs `pattern/PATTERN-child-processes.md:34,37`
  - doc.go now says the listed functions "are the only ways registered processes are **signalled**".
  - The pattern Rule says processes are "**ended** only via … or `QuitRecord`".
  - `QuitRecord` is a signal, not an end: its own doc leaves a survivor to `EndRecord`. The two rule texts disagree on what it is.
- **F4 — NIT, consistency.** `internal/proc/doc.go:30-31`
  - The package doc's Windows note names how each signal sender behaves ("SignalProcess only kills, and SignalGroup returns ErrNoProcessGroup") and that they "return the raw syscall error".
  - It does not cover the new `QuitProcess`, which returns `errors.ErrUnsupported` on Windows and the raw syscall error on Linux.

No throwaway repositories created.

Tool calls:
1. Grepped docs and rule files for the end-function lists, pusher-stderr wording, the `PATTERN.md` one-liners and the `proc/doc.go` signal notes. The context held only the diff hunks, not these surrounding rule texts.
2. Grepped for readers of the takeover log line and the pusher-dir file names, and read `PATTERN-child-processes.md:40-64` in full. The context held only the diff's hunks of that file, not the unchanged bullets and Enforcement section.
3. Filtered the saved output of call 1, which was too large to show inline.
