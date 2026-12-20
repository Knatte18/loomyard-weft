# Fixing the darn-write guard failure

The test-only-code guard failed only on the farm machine `septim`, with parse errors at line 1 of `/srv/lf/gocache/e3/e3b0c442…-d` (the cache file named after the hash of empty content) for the package `tree_sitter_typescript`.
The same tree passes the guard on the local host, so the likely cause is a bad build-cache entry on that machine.
It will keep failing runs placed there until the cache is cleared.
