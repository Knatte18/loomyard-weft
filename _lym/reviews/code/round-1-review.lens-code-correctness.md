```yaml
lens: code-correctness
outcome: reported
```

Task: the code-correctness lens over the diff `99afb537b..HEAD`.

**List: function or branch, case run, result**

1. `Rounds` / `RoundNamed` (`divide.go:70-100`). All three rounds carry a rate above zero, so `Settings.Rate`'s "above zero" contract holds on the fallback path. An unknown name returns a zero `Round` with `ok` false, and the caller refuses it before any rate is used. Correct.
2. `MeasuredRate`, nothing counts (`rate.go:43-59`). I ran nil measurements, a block with `Bytes` 0, a peak of exactly 40,000 (`<= 2*StartTokens`), and another round, model or effort. Each gives `round.Rate, 0`, with no division by zero. Correct.
3. `MeasuredRate`, one block counts. Short, haiku, medium, 20,000 bytes and peak 60,000 gives 2.0 from 1 block. The measured value wins even when it is below the round's default of 2.3, as the doc says. Correct.
4. `measuredRate` (`cli.go:247`):
   - A failing `ReadMeasurements` returns `0, "", err`, and `divide` returns that error before it writes a plan. Correct.
   - With no counted block it returns the round's rate and the "the default: …" text. Correct.
5. `divide`, `rate == 0` branch. `--rate 0` or no flag takes the measured or default rate. `--rate 1.25` skips the read and reports `--rate`. Negative, NaN and infinite rates are refused earlier. With `--model` naming another model, `round` keeps its own `Rate`, so the fallback is the round's default. Correct.
6. `Divide`, packing at rate 2.3 and target 45,000, with the test's files (40, 8,060 and 8,060 bytes):
   - The costs are 92, 18,538 and 18,538 tokens.
   - Block 1 is 20,000 + 92 + 18,538 = 38,630. Adding `src/c.go` gives 57,168, which is above 45,000, so it opens block 2.
   - At 1.25 all three files would total 40,200 and fit one block, so the changed test does tell the new default from the old one. The comment's "about 18,500" is right.
7. `Divide`, `FillOptional` with points (short, long). The value is inserted as data and never parsed as a template. The output has one blank line before the points and one between point 6 and `- Edit these files only`. Correct.
8. `Divide`, `FillOptional` with empty points (doc). `{{if .points}}` is false, `points` is optional so it is no offender, and one blank line remains before the `- Edit` list, as before the change. Correct.
9. `Divide`, render failure. A blank required marker such as `scope` is still refused, since only `points` is optional. The error is wrapped with the stencil's name, and no plan is written. Correct.
10. `Divide`, a hub-edited stencil without the `points` marker. The extra map key is ignored and the prompt renders without points, with no error. Correct.
11. `divideCommand` help (`cli.go:130`, `:154`). The four verbs match four arguments, and the long text's `%d` and `%s` match the two that remain after `DefaultRate` left. The printed help shows 2.30, 1.25 and 1.25 in aligned columns. Correct.

**Findings:** none.

**Tool calls:** none made. No throwaway repository was created.
