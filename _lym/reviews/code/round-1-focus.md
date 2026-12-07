---
round: 1
focus:
  - "internal/gatecli/farmroute.go farmBar, BarNone arm: trace every cause for which e.worktreeToolchain() can fail, including a cancelled context, and every earlier handler of that error. Is the printed cause and way forward right for each, and does placement, recording and fallback behave as before apart from the message?"
  - "docs/gate-farm.md, docs/python-hub.md and farmBar: which calls print the unread-toolchain line? Compare the 'whatever beam.gate_host says' claim with the bar order (host local, --host, farm off and the other earlier bars) and with the board entry's 'a gate call that keeps a tier local for the same reason'."
  - "internal/gatecli/pair.go anchorToolchainLine: does every statement of the line and the new help text hold in the code, including that a listener which read no toolchain drains once the anchor's resolves? Check the farm-disabled, already-running-listener and failed-start paths, and whether the read in pair sees the same PATH and environment as the listener's."
  - "internal/farmlisten/language.go uvPythonToolchain.wayForward with cfg.Build.Command: is the hub's build command always one that makes the .venv from a uv-managed CPython, in a worktree as in the anchor, and does running it as printed work (working directory, environment, replacing an existing non-uv .venv)?"
  - "Every producer of a toolchain read error (go, dotnet, uv, node-dist): with the way forward removed from the errors, does each consumer of CallerToolchain still give the user one? This includes the farm listener's extra-language warning in internal/gatecli/farm.go, which passes a bare directory as the worktree phrase and an empty build command."
  - "internal/farmlisten/node_test.go TestNodeDistRoot dropped its assertion on the way forward: check whether another test holds the same behaviour no looser, or a commit trailer names it."
---

Seed focus from the board entry and the single commit in the review range.
