```yaml
lens: fix-way-forward
outcome: reported
```

Task: check that every way forward the fix introduced can be carried out from the state it names and makes progress.

no findings

I checked each way forward the fix introduced:
- **`lym area stop` (D3):** the new order works with the supervisor alive or dead. The `runproc` end verbs need no supervisor, the scope stop goes over the session bus as before, and the waiting `lym reed attach` still ends after its attach scope.
- **pidfd refusal (D8):** a peer whose pidfd polls readable is refused every verb but `deliver` and `confirm`. That is the same reach the existing "process gone or unreadable" refusal has, so a legitimate sender loses nothing it had.
- **D8 criterion:** the route can be carried out. A pane child passes the `cap-memory` bound (it carries the filter, descends from the supervisor and sits in a pane scope), so it can be moved into its own run scope. Once only a zombie is left, the scope counts as empty (cgroups(7)), so it can be removed.
- **D3 environment criterion:** a pane can read the launcher's, server's and watchdog's `/proc/&lt;pid&gt;/environ` because they share its domain, so the check is reachable.

No further tool calls made.
