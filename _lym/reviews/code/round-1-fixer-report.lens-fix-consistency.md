```yaml
lens: fix-consistency
outcome: reported
```

Task: fix-consistency check of the F1–F7 change set against its surroundings.

1. **LOW** — `internal/reportengine/doc.go` "# Digest" and the `ComputeDigest` doc comment in `digest.go` each describe only part of the new slug resolution.
   - `doc.go` says an event not held by slug "takes the slug its operator post names, and then the slug the board gives its entry's handle". It omits that an event with no handle borrows the handle other events of the span give its slug (`handleOfSlug`). A reader would conclude that a slug-only pre-rename post cannot resolve.
   - The `ComputeDigest` comment states the borrowing but omits that a Slack wait post's slug is read from its text, which is the F2 behaviour.

2. **LOW** — `internal/slackcli/hook.go:39` `operatorMarker = "[operator]"` and `internal/dobbyengine/severe.go:31` `severeHaltPrefix = "[operator] severe halt"` were left as literals while F1 declared `slackengine.OperatorPostPrefix` and `SevereHaltPhrase` as the shared names.
   - Rewording the marker or phrase in `severemention.go` would now move `SevereHaltPrefix` and the digest but not these two.
   - Both literals predate the change, and F1's `fix` did not ask for them. The review's F1 issue text does name `slackcli.operatorMarker` as a repeat.

3. **LOW** — the file headers around the new dependency no longer cover what the change added.
   - `internal/reportengine/seam_enforcement_test.go:2` says production code "imports only the packages whose records it reads". The added `slackengine` import is for post-phrase constants, not for a record it reads.
   - `internal/slackengine/severemention.go:1-2` says the file "decides which outbound posts mention the configured operator". It now also declares the marker and the held, merge-ready and split-ready phrases, which have no part in mentions.

The `docs/overview.md` report bullet agrees with the digest verb's flags. A `git grep` for the older report-list wordings in `.go` and `.md` files did not run: the combined command's first search failed on the `:!_lym` pathspec, so I make no claim about other report lists.

Tool calls (1 of 6):
- One `git grep` Bash call for report-list twins, `[operator]` literals and documents naming `internal/reportengine`. My context had no repo-wide search for these after the change. The report-list part failed with `Unimplemented pathspec magic`; the other two parts returned results.

No throwaway repositories created.
