```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the reviewer's proposals for F25, F26 and F27 that the fixer carried out as proposed.

Proposals challenged:
- **F25** (allow-listed environment for the launcher and everything it starts): I found no case where it breaks anything. The launcher needs only the `LYM_*` binary-path and log settings, which the list keeps. The supervisor and the relay sit outside the domain, so Landlock's ptrace rule already keeps panes from reading their `environ`.
- **F26** (refuse the peer when its pidfd polls readable, strip ` (deleted)`): no breakage. Every daemon request gets a response line that the client waits for (`internal/creelengine/server.go:234-274`, `fail` and `write`), so a legitimate sender is still alive when the daemon reads it. Refusing every exited peer therefore drops no real traffic. A live process cannot sit in a removed cgroup (cgroups(7): removal needs no non-zombie members), so stripping ` (deleted)` never makes a live host process test as inside.
- **F27** (one stop order, `runproc` first): one LOW finding, below.

Findings:

1. LOW. Changed text: D3's stop bullet, "First it ends the hub's in-area runs and hub processes through `runproc`'s end verbs, signalling only a pid whose cgroup is a scope of the area".
   Summary: the first pass's filter covers more than "in-area" processes. D3 defines "a scope of the area" to include the supervisor's own `lym-area-&lt;hub key&gt;.scope`, and that scope holds the supervisor, the launcher, the tmux server and the relay. Run records are written by agents. So a forged record naming the supervisor's or the relay's pid gets that process signalled in step 1, before the scope stop. Under the old scopes-first order those pids were already gone.
   The outcome is harmless, because step 2 stops every scope over the bus whether the supervisor lives or not. But the bullet's word "in-area" does not match its filter. Narrowing the filter to the pane, run and attach scopes, or excluding the supervisor's scope, would make the two agree.
   Evidence: decision-record.md D3 scope-naming bullet ("Every scope of the area is named with the hub key: the supervisor's `lym-area-&lt;hub key&gt;.scope`, and every scope the supervisor makes…"), the D3 line "the hub's records lie in the hub, which agents write", and D12 (the relay is the supervisor's child).

Out of lens, noted only: the `## PATTERN changes` line for `PATTERN-child-processes` still says a run's processes "end only via `internal/runproc`, orphans via `EndProcess`". It does not mention the scope stop that D17 now adds.

Tool calls:
- A grep for `peerPID` in `internal/creelengine`, to find where the daemon resolves its peer. My context held no creel code.
- A read of `internal/creelengine/server.go:225-284`, to check that every request gets a response the client waits for. My context lacked it.
