```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the reviewer proposals the fix carried out as written (F3, F4, F5, F6; F1, F2 and F7 were fixed differently).

**MEDIUM** (changed text: `internal/dobbyengine/scope.go:29` and `_lym/landing/summary.md`, "a host with no user bus, or Windows, logs that at Info alone"; F4)

The proposed wording still states the wrong behaviour for the case F4 was raised on.

- F4's case is a Linux host without systemd whose environment sets `XDG_RUNTIME_DIR`. Such a host can have no user bus at all, yet it logs at Warn and writes a `dobby.log` line.
- The Info branch depends on what the environment names, not on what the host has. `busctlPath` (`internal/proc/processscope_linux.go:69-77`) returns `ErrNoUserBus` only when `!namesUserBus(nil)`. A missing `busctl` or a refusing manager wraps `ErrMemoryCap` alone.
- `internal/proc/doc.go` words it correctly: "Where the environment names no user bus it spawns nothing, and its error wraps `ErrNoUserBus`".
- A change that makes both sites match the code: "a host whose environment names no user bus, or Windows, logs that at Info alone". The trailing "since it never starts one" still fits.

F3, F5 and F6: no findings.

Tool calls:
1. Read `processscope_linux.go:66-98` and `proc/doc.go:75-84`; my context held only grep hits for the user-bus condition, not the body of `busctlPath`.
