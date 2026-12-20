```yaml
lens: fix-code-correctness
outcome: reported
```

Checked the fix's code and test changes for correctness.

no findings

- **New and changed test rows:** the parent's run with the covered code broken showed each one failing: the crash row in `TestRedFirstGate_GitCases`, the four route rows, `NoPreviousContinue` and `StateCancelled`. Those breaks were then restored.
- **Red-first test changes:** the new `cat <log>; exit $(cat <code>)` command leaves the other rows as they were, since their log file is empty. The unjudged helper now builds only the package's own facts.
- **Production edits:** they are comments only, so no signature or behaviour changed for any caller.

Tool calls: none.
