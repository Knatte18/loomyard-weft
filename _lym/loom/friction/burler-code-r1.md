# Fixing the code review of the wake notice change, round 1

One gate call failed because `go vet` died with `fatal error: fault` (SIGSEGV in `go/types.(*PkgName).Pkg`)
on the farm machine septim while compiling `internal/ideengine`, which the change does not touch.
The same call passed on the next run.
