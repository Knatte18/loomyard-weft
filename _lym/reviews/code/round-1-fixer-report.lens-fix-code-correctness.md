```yaml
lens: fix-code-correctness
outcome: reported
```

Task: the fix-code-correctness check of the F1–F9 change set, going through each changed branch with concrete inputs.

**Findings**

1. **LOW, F4 in `internal/boardengine/intake.go`, `importNote`:** an issue labelled only `chore` is now refused with a message that lists `chore` among the types the board knows.
   - Input: issue labels `["chore"]`, no `labels` passed.
   - The new case drops the label, so `typeLabels` is empty.
   - The refusal reads "issue #N carries no type label the board knows (…, chore): pass labels with one type label of …", because it joins all of `vocab.Types` (the `case len(typeLabels) == 0` branch).
   - The message contradicts itself, and passing `chore` as the message suggests is refused for lacking `recur`.

2. **LOW, F6 in `internal/hubview/boardforms.go`:** the new-entry form's default type is not filtered the same way as its choices.
   - `opening("type")` returns the first type of `b.view.Types` that is no sketch.
   - `field` now removes `chore` from the options.
   - Input: a `board.yaml` that lists `chore` before every other non-sketch type, such as to override its description. The form then opens on a value that is not among its options.
   - The shipped `internal/boardengine/template.yaml` lists `bug` first and no `chore`, so default hubs are not affected.

**No defect found in the rest**
- **F1:** `changeEntry` copying `origin.RecurType` into a merged chore that has none is right for the clear-versus-labels and clear-versus-period cases. It does nothing when origin holds no former type.
- **F2:** every caller of `recurTime.in` and `recurKeyStart` passes the right location. The period starts it compares are all midnight UTC, and instants are compared only with `filing` or `at.in`.
- **F3:** an unreadable `recur` or `recur_at` gives "next unknown" with a zero `Next`, so `get` leaves out `recur_next`.
- **F5, F7–F9:** nothing found.
- **Tests:** the parent's red-check run showed the new and changed tests for F1, F2, F4 and F5 failing with the defect in place.

No throwaway repository was created.

Tool calls:
- One grep for `Dropped` docs and the `types` in the board template: my context lacked the shipped type order and the consumers of `Dropped`.
- One grep for the `ImportResult.Dropped` docstring and dropped-label wording: my context lacked that struct field. It raised no finding.
