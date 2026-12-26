---
round: 1
focus:
  - "`pattern/PATTERN-peer-join.md`: compare every rule on who a machine admits with the version before `e779db993` and with the code under `lymnet` and `internal/peercli`, the relay and SSH sections first. Is any such rule still missing, and does each restored or reworded line hold in the code with its stated bound?"
  - "Coverage of the answer key: take each mismatch in the commit message of `e779db993`, both lists, and settle whether the diff decides it from the code, its history and the rule's reason. Where the code breaks a rule by accident, was it fixed here or filed as a `bug` note?"
  - "Where a rule's text gained an exception or a looser bound (daemon-wakeups, child-processes, config-layers, lym-files, fabric-boundary, cli-cobra): does the code show a deliberate reason for each, or was a rule or allowlist widened only to make a mismatch go away?"
  - "`pattern/PATTERN-daemon-wakeups.md`, backoff rule: check each listed fixed-interval wait, its interval, what it spawns and its bound against the code. The list now says these waits alone, so is any other wake that spawns or captures a pane without doubling left out? Is each an exception, as the answer key asks to be decided from the code?"
  - "Exhaustive statements the diff writes: the readers of layer files in `PATTERN-config-layers`, the `os.Executable` sites in `PATTERN-child-processes`, the no-engine packages in `PATTERN-cli-cobra` and the import sets in `PATTERN-leaf-packages`. Does each match the whole tree?"
  - "`internal/buildinfo/leaf_enforcement_test.go`: does the new scan cover the same files the invariant names, under every build tag, and refuse at least what the old allowlist check refused?"
  - "Code comments and docs changed or left beside each settled point (`internal/gatecli/stepsdoc.go`, `docs/benchmarks/running-tests.md`, `llmkit`, `finalize_queue_bisect_test.go`, `testonlycode_linux_test.go`, `lymcwd/enforcement_test.go`, the renamed section of `PATTERN-reed-panes.md`): does each agree with the code, with the matching PATTERN text and with whatever references it, and does existing code or an existing test now break a rule as reworded?"
---

The diff is one commit that is mostly rule text, so the main risk is a sentence that the code does not bear out.
The peer-join rules come first because the decision record says that item matters most.
