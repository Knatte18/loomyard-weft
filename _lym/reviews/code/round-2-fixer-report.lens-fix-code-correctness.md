```yaml
lens: fix-code-correctness
outcome: reported
```

Task: check the correctness of the F1 and F2 code changes.

**LOW**: `TestAptGetContract`, simulated-install comparison (`internal/farmserve/apt_integration_linux_test.go`, `aptCause(got) != aptCause(recorded)`). The test fails on a host whose locale translates apt's messages, with no code broken.
- The recording holds the English line `E: Unable to locate package lym-no-such-package`.
- The run inherits the host's locale, since `cmd.Env = append(aptEnv(os.Environ()), "APT_CONFIG="+config)` and `aptEnv` adds only `DEBIAN_FRONTEND`.
- On this host, `env LANG=nb_NO.UTF-8 LANGUAGE=nb apt-get -s install lym-no-such-package` printed `E: Klarer ikke å finne pakken lym-no-such-package` and exited 100.
- With `LANGUAGE=de` it printed `E: Paket lym-no-such-package kann nicht gefunden werden.`
- The gate run passed under this session's `LANGUAGE=en_US`.
- A possible change is to append `LC_ALL=C` to the contract run's environment. I did not run the test that way.

Nothing else found:
- **`finishProvision` drain loop:**
  - With no waiting lease, the first pass closes `provisioned` and breaks.
  - With waiting leases, each is handed to `queueLease` without `c.mu` held. A lease arriving meanwhile is appended and taken on the next pass, so it cannot pass an earlier one.
  - With `down != ""`, every drained lease is refused. A cancelled one is skipped.
  - `c.down` is written before any close, so the reader goroutine reads it only after the write.
  - A lost connection stops new arrivals, so the loop ends.
- **Callers:** the signature is unchanged. The existing waiting-lease test still sees one entry in `c.waiting` while the Provision is held.
- **`runInNamespace`:** each call builds its own command and buffers. A start failure ends the test through `t.Fatalf`, and a nonzero exit is recorded. The parent's red check showed that the new assertion can fail.
- **F2 test:** the fix added none, so there is none to check against the defect.

Tool calls (I created no throwaway repository):
1. `echo` of the locale variables, `locale -a` and a listing of the `apt.mo` files: my context did not show the host's locale or which apt translations are installed.
2. `apt-get -s install` of the missing package under the `nb` and `de` languages (a simulation that changes nothing): my context did not show whether apt translates the `E:` line.
