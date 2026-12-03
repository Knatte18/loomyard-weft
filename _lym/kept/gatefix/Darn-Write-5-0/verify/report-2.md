The verify command failed with exit code 1.

Full log: /home/knatte/Code/loomyard-LYMHUB/farm-language-seam/.lym/verify/verify-1.log

Failures:

github.com/Knatte18/loomyard/internal/farmserve.TestUpdate/ACallerOfAnotherBuildUpdatesTheFarmOnceItsActiveRunEndsAndHoldsEveryNewGrantTillThen:
internal/farmserve/update_integration_linux_test.go:301: state never held what the test waits for; last = {PID:3858859 Address:127.0.0.1:18859 TokenSHA256:72cd6e8422c407fb6d098690f1130b7ded7ec2f7f5e1d30bd9d521f015363793 BindCause:farmlisten: cannot listen on 127.0.0.1:18859: listen tcp 127.0.0.1...
internal/farmserve/farmkit.go:101: Run() of the listener error = farmlisten: cannot listen on 127.0.0.1:18859: listen tcp 127.0.0.1:18859: bind: address already in use; way forward: run `lym gate farm pair`, which picks a free port when the one in gate.farm.listen is held
internal/farmserve/update_integration_linux_test.go:87: farm server stderr:

gate test: failed runs: tier1 (exit 1); the exit code is tier1's
