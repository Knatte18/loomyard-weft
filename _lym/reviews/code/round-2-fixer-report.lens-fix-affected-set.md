```yaml
lens: fix-affected-set
outcome: reported
```

Task: check that F12's fix covers every bare config-key naming the branch added (lens fix-affected-set).

Unchecked findings: none. F12 is the review's only finding, and I reran its search.

**Coverage in the branch diff:** the calibration doc's fit section and the two `dag` sentences in `internal/batcher/doc.go` now name the keys in full. The other added lines that match are the key definitions in `template.yaml`, whose comments name no key bare, and the plain word "orientation" in the calibration doc's "25k of orientation". The added lines in the stencils and the README matched nothing.

**Findings:**

- **LOW.** Changed text concerned: the sibling of the calibration doc's `## The fit` list, in the change description `_lym/landing/summary.md`.
  - Summary: the same refitted `dag` keys are still named by their last segment there, while the doc and `doc.go` now write them in full.
  - Evidence: `_lym/landing/summary.md:19-23` is a table with rows `orientation`, `message_context`, `target_messages`, `test_file_messages` and `uses_messages`. Line 64 reads "The refit sets `test_file_messages` and `uses_messages` to 0."
  - Weighing note: the review's `fix` did not name this file, and it is a run record rather than a file in the branch diff. `PATTERN-config-key-names` covers a "message, comment, doc or stencil", so whether it applies to the change description is a judgement call.

Tool calls (1 of 6):
- One Bash call: grepped the added lines of the whole range for the batcher key names, plus `_lym/landing/summary.md` and `docs/research/README.md`. My context held only the parent's narrower grep of non-test added lines, and neither of those two files.
