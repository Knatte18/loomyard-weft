---
round: 2
focus:
  - "In internal/gatecli/redfirstdotnet_integration_test.go, TestGateRedFirst_Dotnet: does it tell a crashed toolchain from a wrong red-first verdict both when the shared build crashes in its run and rerun and when a dotnet test run does so after a good build (gateslot.RunnerCrashLine, judgeDotnetRedFirst in internal/gatecli/redfirstdotnet.go, redFirstVerdictExit in internal/gatecli/redfirst.go)?"
  - "In _lym/landing/summary.md: does each claim about the cause of the CLR crash, host runtime versus something the red-first checkout hands the build, rest on evidence the branch holds?"
  - "Where internal/gatecli/build.go#runBuild reruns a crashed shared build: do the descriptions in internal/gateslot/template.yaml (shared_build and build keys), the rerunDelay docs in internal/gatecli/cli.go and the buildDone field doc in internal/gatecli/run.go match what the code does?"
---
