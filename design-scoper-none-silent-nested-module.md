# Scoper none silently skips a nested Go module's tests

`scoper-none-silent-nested-module` · Note · enhancement, gate

Imported from [issue #489](https://github.com/Knatte18/loomyard/issues/489).

## What happened

A tier0 call on a live farm rig was expected to run the tests of two modules. The rig's hub declared no scoper:

> The default `none` takes no Go extras, so no nested module ran and nothing on stderr said so.
> The subtest had to set `scoper: go` itself; finding that took several farm test runs with temporary debug output.

## Why it is abnormal

A gate run that leaves out a nested module's tests looks the same as one that ran them, so the run can pass with tests never run.

## What to do

When the scoper is `none` and the named targets reach a nested Go module that is then not run, say so on stderr or in the result, naming the `scoper: go` setting.

Provenance: lymnet-module-base/weaver-20-farm-provisions-every-module-a1.md
