```yaml
lens: fix-code-consistency
outcome: reported
```

Lens fix-code-consistency: check the fixer's change set against its surrounding docs, callers and twins.

**Findings**

1. **LOW** — `internal/creelcli/doc.go:106`: "The daemon places a tented sender by them."
   - **Summary:** The fix widened the placement to program and EXTERNAL senders judged untented while the hub's switch is on or unreadable. This sibling doc still says only a tented sender is placed.
   - **Evidence:** `placementChecked` in `server.go` now selects that wider set, and the `creelengine/doc.go` and `summary.md` edits say so. The creelcli package doc was left as it was.
   - **Not read:** I did not open the file past line 106, so I did not check whether the sentence needs a change or still reads as true.

2. **LOW** — the `Tenting` seam doc in `internal/creelengine/tenting.go` (`HubTenting`) and the `senderTented` doc.
   - **Summary:** `HubTenting` now has a second consumer, the placement decision for non-strand senders. `senderTented` is the only caller its doc names.
   - **Evidence:** the `HubTenting` doc says only "under which each strand it launches runs in a tent". `HubTenting` is now also read once per request from `placementChecked` for every program or EXTERNAL sender judged untented. A seam doc that names no consumer does not break anything.
   - **Not a finding:** no doc states the old behaviour, so nothing is false.

**Sets I left unchecked**
- F2's set is every doc that says a refusal covers posts only. I searched `creelcli` and `creelengine` non-test Go files for placement wording and found only `creelcli/doc.go:106`. I did not search the markdown docs, `contracts/`, or the rest of the repository for a mention of the refusal.
- F3's set is every other place that names the "end it and start it again, which writes its record" way forward. The earlier grep over `*.go` and `*.md` found the old text only in the `identity.go` message, now reworded. The `summary.md` bullet was updated. I found no remaining twin.
- Tests asserting the old "runs inside a tent in the pane" wording: the earlier grep over the package's `.go` files found none. The `identity_test.go` fragments still match the new messages, since they start at "pane of &lt;strand&gt; by the strand identity records".

**Calls made**
1. `grep` for `PlacedPanes|identity record|placement` over the repository's `.go` and `.md` files, to find sibling docs. It returned mostly unrelated `window_placement` hits, and `creelcli/doc.go` was cut off by the `head`.
2. A narrower `grep` over `creelcli` and `creelengine` non-test Go files, to find the placement docs the fix could have left stale. It surfaced `creelcli/doc.go:106` and `creelcli/tenting.go`.

No throwaway repositories created.
