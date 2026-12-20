The verify command failed with exit code 1.

Full log: /home/knatte/Code/loomyard-LYMHUB/farm-ram-root-from-memory/.lym/verify/verify-1.log

Failures:

github.com/Knatte18/lymnet/farmserve.TestScheduler/FreeSpaceShortAfterATrimAnswersBusy:
scheduler_test.go:329: refusal = "busy: the farm's RAM root has 4000 MB free of 0 MB after a trim, under 4096 MB; way forward: a later run is granted once the farm's other runs free their space; when it stays busy, remove the cache directories `gocache`, `gomodcache`, `nugetpackages`, `deps/uv-l...

gate test: failed runs: tier1 (exit 1); the exit code is tier1's
