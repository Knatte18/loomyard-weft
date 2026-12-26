```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the review's proposals that were fixed as proposed (F2 to F9) and report any case where one is wrong or breaks something.

1. **LOW (F4)**, `internal/boardengine/intake.go`, `importNote`, `case !vocab.Known(label), label == ChoreType:`
   An issue labelled only `chore` now gets a refusal that contradicts itself.
   - `chore` is dropped, so `typeLabels` is empty.
   - The message is "issue #N carries no type label the board knows (…, chore): pass labels with one type label…", built from `strings.Join(vocab.Types, ", ")`, which includes `chore`.
   - It tells the reader the issue's own label is unknown while listing it as known. It also offers `chore` as a label to pass, which the write then refuses because there is no `recur`.
   - A fix is to leave `ChoreType` out of the list in that message.

2. **LOW (F6)**, `internal/hubview/boardforms.go`, `case "type":`
   The new-entry form can open on a value its select no longer offers.
   - `opening("type")` returns the first type in `b.view.Types` that is not a sketch.
   - `board.yaml` may list `chore` itself (see the `choreTypeDescription` comment in `chore.go`). If it is listed ahead of the other non-sketch types, the opening value is `chore`, which the filtered options lack.
   - The browser then selects the first option without saying so, which can be `sketch` if `sketch` is listed first.
   - I did not read how the vocabulary orders a listed built-in type; this rests on it keeping the `board.yaml` order.
   - A fix is to skip `ChoreType` in that loop too.

I found no case against F2, F3, F5, F7, F8 or F9.

Tool calls: none.
