The verify command failed with exit code 1.

Full log: /home/knatte/Code/loomyard-LYMHUB/groundwork-dossier/.lym/verify/verify-1.log

Failures:

github.com/Knatte18/loomyard/internal/boardcli.TestCLI/RunSettings/refuses_an_unknown_profile:
internal/boardcli/verbs_test.go:1334: error "unknown run profile \"heavy\" (known: docs, driver, groundwork, light, research, solid, speed, wide); way forward: name a known profile in the task's profile field, or add profiles.heavy with \"lym config profiles --set heavy='<json object>'\" from th...

github.com/Knatte18/loomyard/internal/boardcli.TestCLI/RunSettings/upsert-batch_refuses_an_unknown_profile:
internal/boardcli/verbs_test.go:1354: error "tasks[0]: unknown run profile \"heavy\" (known: docs, driver, groundwork, light, research, solid, speed, wide); way forward: name a known profile in the task's profile field, or add profiles.heavy with \"lym config profiles --set heavy='<json object>'...

github.com/Knatte18/loomyard/internal/boardcli.TestCLI/RunSettings/merge_refuses_an_unknown_profile:
internal/boardcli/verbs_test.go:1354: error "unknown run profile \"heavy\" (known: docs, driver, groundwork, light, research, solid, speed, wide); way forward: name a known profile in the task's profile field, or add profiles.heavy with \"lym config profiles --set heavy='<json object>'\" from th...

gate test: failed runs: tier1 (exit 1); the exit code is tier1's
