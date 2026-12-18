```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the F8 and F9 proposals as the fixer applied them (fix-proposal lens).

**LOW: over-long line in `pattern/PATTERN-peer-join.md` under `### The WSL bound`**
- Changed text: "A link and a release push go to whoever claims an approved peer's name and public key, which in WSL is the reach this bound already concedes."
- This line is about 140 characters, over the 120-character limit the prose rules set for multi-line prose in files. The `lint-comments` check covers Go comments only, so it did not catch it.
- A split at the comma would break mid-clause, because "which" does not open an independent clause. The fix is the one `doc.go` already got: "A link and a release push go to whoever claims an approved peer's name and public key." followed by "In WSL that is the reach this bound already concedes."

I built three cases against the proposals and each held:
- **F8, `doc.go`:** "Off WSL only the operator's own untagged tailnet machines reach that" matches the Discovery paragraph, which answers only addresses the status lists for untagged, same-user peers.
- **F8, release sentence:** "A received release still installs only once `lymrelease.Install` verified it against the trusted key, newer and probed" restates the existing Link paragraph and contradicts nothing in it.
- **F9:** the loopback bullet sits under Discovery and contradicts no sibling bullet. The Rule line's "only on this machine's tailnet addresses" is the case the new bullet carves out, as the ruling asked.

Tool calls: 0. The context already held every changed file.
