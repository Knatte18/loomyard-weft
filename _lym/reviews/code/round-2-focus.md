---
round: 2
focus:
  - "`uvPythonToolchain.wayForward` in `internal/farmlisten/language.go`: when the `.venv` was made from a system CPython, does following the printed steps in order yield a `.venv` on a uv-managed CPython, with and without a hub build command?"
  - "The line printed for an unread toolchain (`farmBar` in `internal/gatecli/farmroute.go`, `anchorToolchainLine` and the pair help in `internal/gatecli/pair.go`, `docs/gate-farm.md`, `docs/python-hub.md`): do its claims about when it prints and which tier runs stay local match the code?"
  - "The build step printed as a command to run (`gate.build` with its `Command`, `Dir` and `Env`, from `internal/gatecli`): does running the printed line as written reproduce the configured step?"
  - "`farmBar`'s toolchain read in `internal/gatecli/farmroute.go`: what is printed and recorded when the call's context is cancelled during the read?"
---
