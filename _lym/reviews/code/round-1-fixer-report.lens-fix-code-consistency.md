```yaml
lens: fix-code-consistency
outcome: reported
```

Task: fix-code-consistency check of the fix change set.

List of findings whose set I left unchecked: none.

no findings

Calls made:
1. Grepped `send-keys`/`paste-buffer` and `launchStrandLocked`/`stageLaunchScript` callers: my context lacked the full set of typing and launch sites (F1).
2. Grepped the repo for revival and launch-fallback wording and `SetRevival`/`RevivalWrap`/`RevivalFilter`: my context lacked a post-edit search of callers and docs (F2, F4, F6).
3. Grepped docs for launch-script and control-character wording, and `.ResumeCmd` readers: my context lacked the other docs and replay paths (F1, F5).
4. Grepped `pattern/PATTERN-reed-panes.md` and the reed launch files for fallback wording: my context lacked that PATTERN entry and the `panebin.go` header.

No throwaway repository created.
