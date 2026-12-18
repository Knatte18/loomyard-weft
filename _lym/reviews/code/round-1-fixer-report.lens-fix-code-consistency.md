```yaml
lens: fix-code-consistency
outcome: reported
```

Task: consistency check of the F1–F4 fix change set against its surroundings.

**Sets left unchecked:** none.

**Findings:**

- **LOW:** `lymnet/farmserve/doc.go`, `# Shared release` section (around lines 136–148), left unchanged by the F2 fix.
  - **Summary:** the package doc describes the shared-release follow loop step by step, but omits that a release whose parts fail their check is not staged again until the share is written anew.
  - **Evidence:** the section says "It copies the plugin tar into the install directory, which must unpack to the manifest's tree hash" and "it reads the release share … at each change of the share and on a timer". Its only retry statement is "A release refused, or one that cannot be put in place, leaves the server following the share for the next." The new behaviour is stated only on `takeShared` in `sharedrelease.go`.

**Sets checked:**

- **F1:** `writeShare` has the one caller, `Share`, and the search showed no other writer of the share's release.
- **F2:** the package doc above is the only twin I found that lags.
- **F3:** the new entry in `PATTERN-daemon-wakeups.md` agrees with `followRelease`.
- **F4:** I searched for other statements about which deploys reach a farm user and found none that the new sentences contradict.

**Tool calls:**

1. Searched the repository's Go and Markdown files for mentions of the release share and `writeShare`. My context did not hold the full set of sites.
2. Searched docs, `doc.go` files and patterns for claims about which deploys reach a farm user. My context held only one span of `docs/gate-farm.md`.
3. Read two spans of `lymnet/farmserve/doc.go`. The file was not in my context.

No throwaway repository was created.
