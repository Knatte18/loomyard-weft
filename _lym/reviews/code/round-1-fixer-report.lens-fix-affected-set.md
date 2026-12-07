```yaml
lens: fix-affected-set
outcome: reported
```

Task: fix-affected-set lens, rerunning the searches for the set-shaped findings (F1, F2, F3, F4, F11).

Unchecked findings:
- F5, F7, F8, F9, F10 and F12: none rests on a set that a search would widen.
- F6: its premise is the two paths the review named, so I did not rerun it.

No findings.
- **F1:** no remaining text says a read-only Codex launch runs. `Supports`, `knownRequirements` and the parity `Unmet` all cover the new requirement.
- **F2:** the old "answer is dropped" text for the answerer is gone. The remaining "dropped" line in `autonomyengine/doc.go` is about the orch's reply.
- **F3 and F11:** no instruction under `contracts/orchrole` or `contracts/stencils/autonomy` still asks the orch for its own level. The other level mentions describe what lym or the arbiter does.
- **F4:** the rules the review named now have a home.

Tool calls, each a search my context did not already hold:
1. Searched code, docs and patterns for text still describing a Codex read-only launch (F1).
2. Searched contracts, the overview and patterns for lines that branch on a level (F3, F11).
3. Searched production code for requirement enumerations and `Supports` callers (F1).
4. Searched the docs, pattern and summary for text on the forward file and a dropped answer (F2, F3).
5. Searched the autonomy stencils and orch role files for the rules `role-autonomy.md` held (F4).

I created no throwaway repository.
