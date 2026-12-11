```yaml
lens: walkthrough
outcome: reported
```

Walkthrough lens: I ran each decision's mechanism end to end on one concrete case and checked the end state against the decision's stated purpose.

**Decisions walked:**
- **D1:** case is a status at `Finalize` Done with `Friction-Reflect` next, resumed under the new binary. The stub returns Done and spawns no agent, and `Land` then finds the notes still live because no reflection archived them. Purpose met.
- **D2:** case is a run that writes `Plan-Write.md`, gets a goto back to `Run-Shed`, and its re-run child writes a second note. Because `friction.NotePath` never overwrites, the re-run child writes `Plan-Write-2.md`. The name mark copies only that new note on the second `Land`. Purpose met. A second case breaks it: a slug reused after `lym batten cleanup` while that slug's old copies still wait in the hub directory. That case is finding 1.
- **D3:** case is two slugs, each landing notes into `runs/&lt;slug&gt;/`. The record, the retry state and the lock sit beside `runs` and do not collide with any slug. Purpose met.
- **D4:** case is a beam dobby that starts a reflection over five slugs, then reaches a report, and separately a deadline. Under the lock it counts, copies to the attempt directory, writes the record and releases the lock. It then starts the agent and adds the GUID. On settle, its own runner stops the strand and it deletes the covered hub paths. A note that lands later under a new name stays. A deadline counts a failed attempt and sets the next start. Purpose met, except that the input to the prompt's note list is unclear (finding 2).
- **D5:** case is notes from two slugs. A grouped list with one heading per slug and a provenance line naming the slugs and files works. Purpose met if the list names the agent's readable copies (finding 2).
- **D6:** case is a run at `Close-Window` with one client attached through a Konsole window. The row runs `{lym} reed detach {task_dir}`, shaped like `open_window_command` (`{lym} reed window {task_dir} --title {title}`, `internal/battenshed/template.yaml:2`). The client is detached and `lym reed attach` returns tmux's exit code through `handOver` (`internal/reedcli/attach.go:139`). The window closes only on exit 0, which the record names unverified. A later resume reads the predicate, current row `Close-Window` or later, and does not reopen. Purpose met, given the unverified exit status the record already states.
- **D7:** no mechanism to walk.

**Finding 1**
- **Severity:** MEDIUM
- **Class:** design
- **Location:** `_lym/discussion/decision-record.md#D2`
- **Summary:** D2's rename into place overwrites a same-named copy already in the slug's run subdirectory. When a slug is reused, either an unreflected older note is lost, or a newer note is deleted unreflected by D4's settle of a record that covers the older one. That breaks D4's rule that a note which reached the directory after the record was written stays for the next reflection.
- **Walk:**
  1. A run of slug S hands on `Plan-Write.md` to `runs/S/`. The count stays below `reflect_every`, or a reflection covering `runs/S/Plan-Write.md` is in flight.
  2. The operator runs `lym batten cleanup --apply`, which `doneSlugRefusal` names (`internal/battencli/arm.go:996-999`), and runs S again.
  3. The fresh seed clears the mark through `ClearRunMarkers` (`internal/battenshed/rownotice.go:37-60`), and the fresh worktree's first note is `Plan-Write.md` again (`internal/friction/friction.go:146-149`).
  4. `Land` renames that note onto `runs/S/Plan-Write.md`.
  5. D4's settle deletes "every covered note in the hub directory" by path, which now holds the new note.
- **Evidence:** `decision-record.md` D2 (lines 58, 60) and D4 (lines 98, 112).
- **Fix:** the hand-off copies under a name that is not taken in the run subdirectory, for example through the same non-clobbering rule `friction.NotePath` uses, so a rename never replaces an existing copy.

**Finding 2**
- **Severity:** LOW
- **Class:** consistency
- **Location:** `_lym/discussion/decision-record.md#D4`
- **Summary:** D4 says the covered-notes list and the prompt's grouped note list both read the one `runs/&lt;slug&gt;/` scan. The covered list holds hub-directory paths, but the agent can only read the attempt directory's copies. The record does not say which directory the prompt's scan reads, so a scan of the hub directory hands a tented agent paths it cannot open.
- **Evidence:** `decision-record.md` D4 lines 106-108 (the record holds hub paths, and the agent starts "over the attempt directory's copies"), line 118 (the agent reads only inside its own worktree), lines 124-125 (one scan feeds both lists), and D5 line 140.
- **Fix:** state that the prompt's note list is the scan of the attempt directory, and that the covered-notes list is the scan of the hub directory.

**Tool calls:**
1. `internal/friction/friction.go` function list and `internal/battenshed/template.yaml` window keys: how notes are named, and the shape of the Open-Window command that `Close-Window`'s default copies. The manifest did not hold either.
2. `internal/friction/friction.go:120-160` and the `NotePath` callers: whether a re-run child's note gets a new name or reuses an old one, which decides whether D2's name mark works. The manifest did not hold it.

I created no throwaway repository.
