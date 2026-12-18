```yaml
lens: fix-proposal
outcome: reported
```

Task: fix-proposal lens, looking for concrete cases where the review's proposed changes, as carried out, are wrong or incomplete. I traced these by reading the code and ran none of them.

1. **MEDIUM: `endOfHereDocumentBodies`, the `!ended` fallback (F3 proposal).** The fallback only works when no later line equals the delimiter, so a reused delimiter still hides a git call.
   - Case: `x=$(cat <<EOF\nfoo\nEOF)\ngit commit -m x\ncat <<EOF\nbar\nEOF`.
   - Bash ends the first body at `EOF)` (the review confirmed this for `E)`) and runs the commit.
   - The audit reads past `EOF)`, finds the second document's `EOF` line, returns `data=true` and skips the commit.
   - No word triggers `mayRunShellCode`: `x=$(cat` is stripped as a prefix assignment. The old splitter caught this.
   - A possible fix is to return `data=false` when a body line starts with the delimiter followed by `)`.

2. **MEDIUM: `mayRunShellCode` and the `splitShellSegments` doc (F1/F4 proposal).** A shell in an output process substitution is invisible to the runner check.
   - Cases: `cat <<E > >(bash)\ngit push\nE` and `tee >(sh) <<E\ngit push\nE`.
   - The `>` case in `splitShellText` sets `dropNextWord`, so the word `(bash)` or `(sh)` never reaches the segments. The body is skipped, although bash runs it.
   - The old splitter caught this, and the new comment "a word outside the bodies names a shell-code runner" is false for it.
   - A possible fix is to keep the word when `>` or `<` is followed by `(`, or to treat `>(` as making the bodies not data.

3. **LOW: `shellCodeRunners` and `shellCommandWrappers` (F4 proposal).** `sudo -s <<E\ngit push\nE` and `sudo -i <<E` start a shell that reads the body, but no word is a runner and no word is unreadable. The body is skipped, and the old splitter caught it. A possible fix is to count `sudo` or `doas` with `-s` or `-i` as a runner.

4. **LOW: the same rule (F1 proposal).** A body written to a script and then run has no runner word: `cat <<E > x.sh\ngit commit -m x\nE\n./x.sh`. The old splitter caught it. No word list closes this, so it is a limit to accept or to state in the summary's design notes.

I made no tool calls and created no throwaway repositories.
