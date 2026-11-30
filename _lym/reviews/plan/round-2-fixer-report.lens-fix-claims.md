```yaml
lens: fix-claims
outcome: reported
```

fix-claims lens: check that each sentence the fix added or rewrote, and each fact it states about the code, holds at HEAD.

no findings

I checked each of these claims against the code:
- Card 6 says `replayWeft` reads nothing after `cherryPickOnto`. This holds: `replay.go:499-509` only fills the outcome.
- Card 6 says `StoreBolt` reads the baseline for every replay. This holds: `replay.go:807-814` reads the baseline unconditionally after the pick.
- Card 6 says `KindCommitsDropped` is recorded before the end read, so a failed end read still records it. This holds: `replay.go:827-833`.
- Card 6 says a reader that returns nil keeps the flow going. This holds: `executor.go:138-141` ends the flow only on a read error.
- Card 6 says a refused restore is joined into the cause, "as `restoreOnFailure` does". This holds: `replay.go:798-801` calls `errors.Join(cause, err)`.
- Card 6 moves `KindRepoAdvanced` to a done Bolt flow only. This holds: `replay.go:834-836`.
- Card 7 says the marker is read only with no standing move record, and that either stop comes before the fetch. This holds: `pull.go:136-145`.
- Card 11 says the stale removal reads after the wire and the scratch link, whatever their outcome. This holds: `reconcile.go:271-286` has no return between the wire, the scratch link and `applyStaleRemoval`.
- Card 11 says a failed desired-names read or scan skips the removal with today's note. This holds: `reconcile.go:625-635`.
- Card 11 says `fslink.CreateDirLink` creates the link's parent, the anchored directory. This holds: `prepareLink` runs `os.MkdirAll(filepath.Dir(link))` (`fslink.go:55`), and each junction's link is `filepath.Join(l.WorktreePath(), l.AnchorRel, name)` (`junction.go:67`), the directory `scanOnDiskJunctionNames` lists (`reconcile.go:547`).

Tool calls:
- One grep of `prepareLink` in `internal/fslink` and of `WarpJunctionsHere` in `internal/fabricengine`. My context had only `CreateDirLink`'s doc comment, not the code that creates the parent, and not where a junction's link sits.
