# Fork audit misses a push-redirect key held in a shell variable

`burler-push-redirect-var-key` · Task · bug, burler · running · Code-Burler-Review

## Seen

The commit that landed burler-audit-shell-var-dir (9128f0e55) notes a gap it leaves open, found by reading the code and not run:
`namesPushRedirectKey` in `internal/burlerengine/cluster.go` matches literal key prefixes only.
A config key held in a variable the audit has not expanded, as in `git config $k /srv/target` followed by `git push`
where `$k` is `remote.o.url`, can pass the fork audit's push-redirect check.

## Idea

Expand the key through the same same-command variable resolution the audit now uses for `git -C` directories (`shellVariables.expand`),
and treat a `git config` whose key stays unresolved as naming a push-redirect key, so the check refuses rather than passes.
