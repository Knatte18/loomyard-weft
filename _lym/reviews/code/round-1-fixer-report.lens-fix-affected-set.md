- LOW, F1 set. Two doc comments still say "once" with no reboot or closed-window case: `internal/gatecli/farmdoc.go:28` and `internal/lymdirs/dirs.go:290`.
- The printed line at `internal/gatecli/pair.go:282` says "Run … once"; `pair_integration_linux_test.go:555` pins the substring "once on the farm machine".
- `docs/gate-farm.md:77`, "run once on the farm machine", is about a second hub's pairing, not about when to re-run.
- F3 set: no findings. Logon-task wording appears only at `internal/gatecli/farmssh.go:178-179` and `:192`, both consistent with the script removing the task.

Unchecked: the script template's header and step comments, and `docs/gate-farm.md` lines 59-61.

Tool calls:
1. `grep` for the "run once / and again after" phrasing across `.go`, `.md`, `.cmd`: the review named only two sites.
2. `grep` for `farmSetupTitle` and logon-task wording: F3's set was not in my context.
3. `sed` of `dirs.go:286-294`, `farmdoc.go:24-32`, `pair.go:280-285` and `gate-farm.md:75-78`: I needed the exact text of the "once" hits.

No throwaway repositories created.
