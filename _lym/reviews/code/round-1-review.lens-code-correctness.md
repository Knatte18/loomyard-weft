```yaml
lens: code-correctness
outcome: reported
```

Lens code-correctness: I ran each branch and error path the diff adds or changes, one concrete input at a time.

**Per branch, the case I ran and whether it is correct**
- `checklistPoll`, hook nil (`waiting == nil`), state running: `waitNote` is "" and `waitErr` is nil, so the line reads `running <row>, waiting on no gate, lock, verify or agent`. The code does what it says, but the claim in that line is unchecked (finding 1).
- `checklistPoll`, hook returns a note and a nil error: the note's text reaches the line as `waiting <note>`. Correct.
- `checklistPoll`, hook fails (`ReadMarker` decode error): the zero note's text is "", `waitErr` is set, and the line takes the `wait unreadable` branch. Correct, apart from a multi-line error text (finding 2).
- `checklistPoll`, state not running: the hook is not called and both values stay zero. Correct.
- Running, note non-empty and error nil: `waiting <note>`. Correct.
- Running, note empty and error set: `running Build, wait unreadable: <err>`. Correct for a one-line error; a yaml.v3 error is multi-line (finding 2).
- Running, note empty and error nil, with a row such as `Code-Bouncer` whose agent is mid-turn: the line claims `waiting on no … agent`. Wrong result (finding 1).
- Running with an empty `CurrentProducer`: the line reads `running , waiting on…`. Malformed, but I found no evidence that a running status file can hold an empty producer. No finding.
- Paused, `PauseReason` empty: `paused, waiting on a resume`. Correct.
- Paused, `PauseReason` "goto to X (by Y)": `paused, waiting on a resume: goto to X (by Y)`. Correct; the writers in `goto.go:145`, `goto.go:281` and `run.go:969` produce one-line reasons.
- Blocked or failed, `Activity.Wait` empty: `blocked at Review, waiting on a resume`, and `%s` renders the State string. Correct.
- Blocked or failed, `Activity.Wait` set: `wait <reason>`, unchanged. Correct.
- Done or cancelled, or status not found: `waiting on nothing`. Correct.
- `renderChecklist` now passes `waitErr` through to `checklistWaitLine`. Correct.

**Findings**

1. MEDIUM, design. `internal/loomcli/checklist.go:827`, `checklistWaitLine`'s running fallback.
   - Summary: the line claims `waiting on no gate, lock, verify or agent`, but no input it is handed can tell it that no agent is working. A row whose agent is mid-turn, the common case for every agent row, therefore shows a false "no … agent". The test rows pin exactly this (for example `running Code-Bouncer, waiting on no gate, lock, verify or agent`, `checklist_test.go` row at diff line 313).
   - Evidence: `internal/shuttleengine/waitmark.go:35-39` says the shuttle marker's label is only `gate <entry name>`, `background shells` or `held`, so an agent running its turn writes no marker. `internal/loomcli/reviewstatus.go:162-176` falls through to `noWait` when no marker is live.

2. LOW, design. `internal/loomcli/checklist.go:823`, the `wait unreadable` branch.
   - Summary: `waitErr.Error()` is put on the line as is.
   - A yaml.v3 unmarshal type error (for example "yaml: unmarshal errors:\n  line 3: …") is multi-line. `verifytree.ReadMarker` wraps such errors, as do the gate wait and shuttle marker readers, all of which import yaml.v3.
   - On such an error the frame's last line is split over several lines, so the wait line stops being one line.
   - Evidence: `internal/verifytree/marker.go:56-57` wraps `yaml.Unmarshal`. `internal/statuspane/pane.go:89,108` join `Lines` with "\n" and draw them raw, so an embedded newline breaks the line.

Tool calls:
1. `sed checklist.go:200-240,800-848` plus a grep for `PauseReason` writers: the full `checklistWaitLine` body, which the diff showed only in hunks, and the sources of the pause reason.
2. A grep of `statuspane` `Lines` and of the yaml imports: how a frame line is drawn, and which library the hooks' readers decode with.
3. `sed statuspane/pane.go:60-160`: the redraw path, to see how an embedded newline is drawn.
