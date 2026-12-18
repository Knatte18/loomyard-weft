# Stop: the tenter namespaces probe fix belongs in the tenter module

This change makes no code change in this repository.

## What stays broken

`runNamespacesProbe` in `cli/namespace_linux.go` of `github.com/Knatte18/tenter` v0.10.0 finds its own binary with `os.Readlink("/proc/self/exe")`.
It then clones and mounts that path and its directory.
Once an install renames a new binary over the running one, the link reads `<path> (deleted)`, and the mount fails.
A start under way then reports an enforced namespaces layer as missing.
`StartThroughReplacement` in `internal/tenting` already starts tenter again for the starts this repository waits on: the check starts and the git runner.
Agent pane starts and revivals, and an operator's `claude run`, can still be refused in that window.

## Design decisions

- The fix goes into the tenter module.
  The probe must stop depending on the binary's path, for example by reaching the binary through `/proc/self/exe` or a descriptor of the open file.
  That work is handed to the tenter repository's maintainers, and this repository edits no copy of it.
- No retry is added to pane starts.
  A pane runs tenter straight from its shell line, and the operator's session runs with tenter holding the terminal.
  In both, the refusal goes to the terminal.
  Its exit code, 125, is the same for every refusal, so spotting this cause would mean piping every interactive session's standard error through a wrapper.
- Once a tenter release carries the probe fix, a later change bumps `go.mod` to it.

## Way forward

Fix `runNamespacesProbe` in the tenter module and release it, then raise the `github.com/Knatte18/tenter` requirement in `go.mod` to that release.

## Merge danger

**Door:** two-way
**Blast radius:** none
