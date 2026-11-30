# Fixing the darn-write comment-wrap failure

My comment edit was already committed (`b915dfc45`, subject without the `fix:` prefix) by something other than my session when I came to commit it,
so my `git commit` found a clean tree.

The gate also failed once on an `index.lock` race in `TestSmokeBootstrapLifecycle` (`internal/loomcli`), unrelated to the change;
it passed when run alone.
