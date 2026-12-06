```yaml
lens: fix-affected-set
outcome: reported
```

Findings for the sets under F5 and F6: no findings.

- **F5:** `grep` for `RidesEverySettingsDocument` finds no reference left outside the review file. This covers the deleted test's name in code, comments and docs, including the comment in `checkOpenCreelFiles` that the fixer removed.
- **F6:** every site that says which sessions carry the web hook now agrees with the "in a hub" qualifier.
  - `docs/overview.md:801` says "every opened session in a hub".
  - `claudeengine/doc.go:367` and `doc.go:483` carry the qualifier and name the web hook.
  - `settings.go:73`, `settings.go:226`, `settings.go:242` and `settings.go:517` make no "every opened session" claim.
  - `pattern/PATTERN-hub-events.md:20` says "an engine's" hook, with no overclaim.
- **F1, F2, F3, F4 and F7:** not checked. They are not sets, and F1 is deferred.

Tool calls made:
1. `grep` for `RidesEverySettingsDocument` and for opened-session or web wording in the `.go` and `.md` files. My context lacked a repo-wide search of both.
2. `grep` for `hook-web`, `WebLookup` and "web hook" outside tests. My context lacked the full list of sites that name the hook.
3. `sed` of `settings.go:222-230` and `PATTERN-hub-events.md:18-24`. My context lacked their wording on which sessions carry the hook.

Throwaway repositories created: none.
