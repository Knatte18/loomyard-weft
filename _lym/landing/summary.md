# Send the lowest version each NuGet dependency admits to a farm run

A .NET test run on a farm restored the source projects of a solution without lock files but failed on its three test projects.
Each failed with `NU1301`, the feed being out of reach.
The hub had sent every package the test projects' `project.assets.json` files list as libraries, 13 in all.
The run record's `sent_dependencies` shows all 13.

NuGet's resolver reads more than the versions it picks.
For each dependency range it reads the lowest version the range admits, even when a higher version wins elsewhere in the graph.
`Microsoft.Testing.Extensions.VSTestBridge` 1.5.3 depends on `Microsoft.TestPlatform.ObjectModel` 17.12.0,
while `Microsoft.TestPlatform.TestHost` 17.14.1 pins 17.14.1, which wins.
The restore on this machine fetched 17.12.0 into the global packages folder, but the assets file lists only 17.14.1 among its libraries.
So 17.12.0 never travelled, and the farm's offline restore asked the feed for it.
The source projects reference no package, so their restores never reach a feed.

## Change

`internal/farmlisten`'s read of a .NET worktree now also names, for each library in an assets file's `targets`,
the lowest version each of its dependency ranges admits.
A bare version and the first bound of a `[`-opened range both count.
A range with an exclusive or absent lower bound, or a floating version, names nothing,
since no single version is what the resolver reads first.
Lock files are read as before.
A restore that uses a valid lock file takes the locked versions and reads no lower one,
which is why the existing farm fixture test, whose projects write lock files, passed.

`TestWorktreeDependencies` gains assets `targets` entries.
Their rows cover a bare version, a bounded range, a pinned range, an exclusive bound, a floating version and a project library's dependency.
On the merge base the read leaves out every one of those versions, so the row fails there.

## Design decisions

- A lower bound the hub's own global packages folder lacks makes the send fail with the existing "packages are missing on this machine" refusal.
  That happens only when the bound version was never published, as NuGet's `NU1603` warns.
  A farm restore then fails anyway, since it cannot list a feed's versions offline.
- The entry asked for proof by a farm run of the lym-csharp solution's test tier.
  That run needs the fixed binary on the hub and a farm, so it is not part of this change.
  From the 13 packages sent before, it should now also send `Microsoft.TestPlatform.ObjectModel` 17.12.0.

## Merge danger

**Door:** two-way
**Blast radius:** farmlisten
