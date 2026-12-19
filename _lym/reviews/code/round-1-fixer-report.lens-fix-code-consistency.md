```yaml
lens: fix-code-consistency
outcome: reported
```

Task: consistency check of the round's fix change set against its siblings, docs and sets.

**Sets left unchecked:**
- F3: I did not establish whether the in-process pass reaches the bare `go` statements in `internal/loomshed/samplersession.go:198` and `:482` and `internal/verifytree/verify.go:614`. The `summary.md` list of goroutines left bare names none of them. This is not raised as a finding.
- The other findings' sets are covered.

**Findings**

1. **LOW** – `internal/dobbyengine/loop.go` `tick` doc, and `passpanic.go` `owePanicReexec` and `reexecWhenIdle` docs: all three are stale since F2.
   - `tick` says "So does a pass that panicked in this process image", meaning it holds every pass "until the re-exec".
   - `owePanicReexec` says it "holds every pass until then".
   - `reexecWhenIdle` says it "re-execs at once when a panicked pass owes it".
   - Evidence: `tick` computes `d.passesHeld = d.panicReexecDue(now) || ...`, so after a failed re-exec the passes run until `panicReexecRetryAt`, and the re-exec waits until then.

2. **LOW** – `internal/dobbyengine/doc.go`, the new loop-list bullet: "owes a re-exec once no pass is in flight; no pass starts till then" leaves out that a failed re-exec releases the passes and is retried a probe interval later. It was cut to fit the file-length cap, and the sentence as it stands is false after a failure.

3. **LOW** – `pattern/PATTERN-leaf-packages.md` (`## internal/gopanic`) and `docs/overview.md:429`: both describe `gopanic` only as handing a panic to the context's catcher.
   - F3 added `gopanic.Group`, which raises the panic on the waiting goroutine and takes no context.
   - `fabricengine`, whose ordinary CLI verbs are not only the dobby's pass, now imports the package for it.
   - The package doc in `gopanic.go` was updated; these two were not.

**Calls made**
- Grep of `dobbyengine`, `beamcli` and `docs` for re-exec and hold wording: the context held only some of those sites.
- Grep of `docs`, `contracts` and the engine packages for halt, baseline and `gopanic` wording: cross-references outside the files read. The output was too large and added nothing I used.
- Grep for `go` statements and `RunView` producers in other packages: the fixer's grep did not cover `loomshed` or `verifytree`.
- Grep for `gopanic` in `docs` and `pattern`, plus `replaced` and `reexec` in `parked.go`: not in context.
- Read of the `gopanic` section of `PATTERN-leaf-packages.md`: not in context.
