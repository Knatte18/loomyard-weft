# A Go toolchain crash on a farm machine fails the gate call

`vet-toolchain-crash-unseen` · Note · bug, gate, farm

Imported from [issue #565](https://github.com/Knatte18/loomyard/issues/565).

A gate call failed because `go vet` itself crashed on a farm machine while compiling `internal/ideengine`, a package the change under test did not touch.
The note quotes `fatal error: fault`, a SIGSEGV in `go/types.(*PkgName).Pkg`.
The same call passed on the next run.

A toolchain or machine crash says nothing about the change, yet it failed the call, and the agent had to diagnose it and run the gate again.

What to do: have the gate recognise a crash of the Go toolchain, re-run that step once, and report the crash with the machine's name,
so that repeated crashes on one machine show up as a machine fault.

Provenance: wake-notice-flood/burler-code-r1.md
