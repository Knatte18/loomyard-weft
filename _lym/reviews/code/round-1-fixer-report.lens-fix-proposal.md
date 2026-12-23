```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the review proposals the fix carried out as proposed. I made no tool calls and created no throwaway repository.

1. **LOW: `internal/gatecli/doc.go`, `# Card fixer`, the F7 sentence.** The sentence sits where it makes the next one read wrong.
   - The text now reads "It then runs the gate again. A live fixer an earlier run left is waited on, and its files are formatted the same way, before the gate runs. It appends the fixer's reply or the dead note to the re-run's stderr".
   - "It appends" now follows the live-fixer sentence, so it reads as applying to that path.
   - `settleLiveFixer` appends no reply or note, and that path has no re-run. Moving the sentence to the end of the paragraph, or to before "On a red verdict", fixes it.

2. **LOW: `docs/languages.md`, under `formatter`, the F6 sentence.** It splits the description of the row-end step.
   - "The files a card gate's cold fixer leaves are formatted before the gate runs again" is now directly followed by "The gate's pass carries over to the formatted tree" and "That step leaves a file of any language under a `testdata` directory".
   - At that point no gate has passed, and "That step" no longer clearly means the row-end step.
   - Moving the sentence after the `testdata` sentence fixes it.

3. **LOW: `fixAndRerun` and `settleLiveFixer` passing `left` to `appendFixerTreeFindings` (F3 as proposed).** The guard can name a path that is no longer dirty.
   - Take a file outside the card's work that is formatted at HEAD (`var x = 1`), which the fixer leaves uncommitted as `var x =1`.
   - `left.Dirty` holds it, and the formatting writes it back to HEAD's bytes, so `settled` is clean.
   - The call still fails with "left edits uncommitted ... `x.go`" and the way forward "commit those paths on their own", which cannot be carried out because there is nothing to commit. Running the call again does pass.
   - Before this fix the guard judged the formatted tree and the pass stood.
   - One remedy is to report only the paths that are dirty in both `left` and `settled` for the "left uncommitted" line, while `cardWorkGone` keeps judging `left`.

I built no breaking case for F1, F2, F4, F5 or F8.
