```yaml
lens: fix-code-consistency
outcome: reported
```

No findings.

Set checked: every use of `keysPerCase` and `sampleKey` in the package, and any text there that names a key count. All uses derive from the constant: `sampleKey` at line 76, the loop at 452, the timeout bound at 479 and the message at 480. No comment or doc in the package, apart from `report.md`, states 200 keys. I left `report.md` out of the search on purpose, since the summary says it records the earlier run and stays as it was.

Unchecked: F2 is `decision`-class and held by the parent, so I did not check it.

Calls made:
1. `grep` over `docs/research/reed/typing-lag`, excluding `report.md`, for hardcoded key counts and `keysPerCase` and `sampleKey` uses. My context did not hold the other files in the package.
