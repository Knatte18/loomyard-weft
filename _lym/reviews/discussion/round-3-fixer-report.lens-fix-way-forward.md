```yaml
lens: fix-way-forward
outcome: reported
```

Lens: fix-way-forward, checking that each way forward the fix introduced can be reached and makes progress.

Ways forward the fix introduced:
1. D1: the closing server's 409 names the hung autonomy-setter child's process id, and the operator ends that process.
2. D9: the anchor move's waiting note names each `view-action` child's verb and owner, with the end action on its item as the way forward. This now covers beam owners too.
3. D9's acceptance criterion: a tier1 anchor test where a local beam's slug holds a record.
4. D15: no new way forward; the framing sentence states a bound only.

Findings:

- **MEDIUM** — D1, "it holds them until it ends, and the closing server's 409 names that child's process id, which the operator ends."
  The operator sees this way forward only by starting a new action while the server is closing.
  The server is marked closing only on a binary replacement (D1).
  A hung setter child also holds the idle exit, and D15's mode switch waits on it too ("ends that server, once no action is in flight as D1's re-exec waits").
  In both of those cases no 409 is ever answered. The operator running `lym view open --dev <dir>` waits with nothing that names the process.
  Evidence: D1 says the 409 answers "every new action but D9's end of a running child" only "while closing". D15's switch names no note for its wait.
  The way forward has to show where the wait shows: in the page's mark for the autonomy switch, and in `lym view open`'s wait note.

- **LOW** — D9, "its waiting note naming each such child's verb and owner and, as the way forward, the end action on its item in the hub view."
  For a child under a beam's slug, the item sits on the page of the hub that owns the beam's run. The note names the owner but not the page to open.
  The way forward can be reached, but the reader must find the item.
  Evidence: `dobbyOwner` returns the worktree slug for a beam (`internal/fabriccli/anchordeps.go:96-100`), so the owner the note names is the beam's slug. That is enough to locate the run. Minor.

The anchor test row in item 3 can be reached: `dobbyWorktrees` includes local beams for a prime move (`internal/fabriccli/anchor.go:370-383`).

Tool calls:
- One grep of `internal/fabriccli` for `dobbyOwner` and `passesInFlight`. The context lacked how a beam's owner is named and how the existing wait loops over worktrees.

I created no throwaway repositories.
