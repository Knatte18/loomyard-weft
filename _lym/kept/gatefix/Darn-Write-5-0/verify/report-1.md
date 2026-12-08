The verify command failed with exit code 1.

Full log: /home/knatte/Code/loomyard-LYMHUB/area-to-tenter/.lym/verify/verify-1.log

Failures:

github.com/Knatte18/loomyard/internal/testkit.TestGofmt_ModuleFilesAreFormatted:
internal/testkit/gofmt_test.go:91: internal/areacli/inside.go:145: not gofmt-formatted; current "\t\tEnv:areaengine.Env(os.Environ(), areaengine.EnvRoots{", formatted "\t\tEnv: areaengine.Env(os.Environ(), areaengine.EnvRoots{"; run "lym loom fmt internal/areacli/inside.go" to rewrite the file t...

gate test: failed runs: guard tier0 (exit 1); the exit code is guard tier0's
