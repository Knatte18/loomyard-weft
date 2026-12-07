```yaml
lens: fix-affected-set
outcome: reported
```

Task: fix-affected-set check of the F1 and F3–F6 fix changes.

Unchecked findings: none. F2 is decision-class and was not fixed.

**LOW**
- **Changed text:** the F5 fix to the `rerunDelay` docs in `internal/gatecli/cli.go` (the `newCommand` parameter doc and the `testRequest` field).
- **Summary:** a third doc of the same delay was left unchanged. The `defaultRerunDelay` comment at `internal/gatecli/cli.go:46-48` still describes only a tier's rerun.
- **Evidence:** it reads "defaultRerunDelay is how long a tier waits before its one rerun. / The tier failed on a resource shortage or crashed its test runner." `Command()` passes that constant as `rerunDelay`, and `build.go:55` waits it before the crashed build's rerun. The review named only the other two sites.

The other sets are covered:
- **F4:** the other shared-build descriptions I checked already state the rerun (`gatecli/doc.go`, `overview.md`, `dotnet-hub.md`, `PATTERN-gate-slot.md`, `gateslot/config.go`, `template.yaml`).
- **F6:** the `buildDone` field doc is its only description.
- **F1:** `TestGateRedFirst_Dotnet` is the only test the search shows running `red-first` against a real `dotnet`.

Tool calls:
1. grep for the shared-build and "once per call" descriptions: my context held only partial matches.
2. grep for `rerunDelay`, `buildDone`, `FindRunnerCrash` and `dotnet` tests: needed the current sites after the edits.
3. `sed` spans of `doc.go`, `overview.md`, `config.go`, `run.go`, `cli.go:44-49` and `langtable.go`: the following lines of those matches were not in my context.

No throwaway repository created.
