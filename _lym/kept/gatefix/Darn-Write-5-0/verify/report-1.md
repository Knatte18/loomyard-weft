The verify command failed with exit code 1.

Full log: /home/knatte/Code/loomyard-LYMHUB/dobby-live-driver-noise/.lym/verify/verify-1.log

Failures:

github.com/Knatte18/loomyard/internal/battencli.TestRunCmd_HeldRunLockRefusesNamingTheLockPath/a_batten_driver_holds_the_driver_lock:
internal/battencli/run_test.go:640: run() exit code = 82; want 1; output: {"error":"battencli: a batten driver already drives this run; way forward: `lym batten status some-slug` shows the run, and the live batten driver settles it","ok":false}

gate test: failed runs: tier1 (exit 1); the exit code is tier1's
