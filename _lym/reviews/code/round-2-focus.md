---
round: 2
focus:
  - "In tools/deploy/main.go `run` and tools/deploy/release.go (`pushedGate`, `signRelease`, `writeRelease`): can the checkout's HEAD or working tree change between the read of the release commit and the signing (during the plugin sync, `go build` or the `lym gate test` release gate) and still end in a signed release naming a commit whose sources the binary or the gate did not see?"
  - "When a deploy ends without writing a release because HEAD moved, settle which routes can move the prime checkout's HEAD while a deploy runs (read `landProducer.Call` and `landProducer.deploy` in internal/battenshed/land.go, including what the LandLock covers) and whether each route is followed by a deploy that releases the newer commit."
  - "For a HEAD move at each point of a deploy, including before the build stamps lym: what exit code does tools/deploy return, what does the Land row in internal/battenshed/land.go do with it, and does that meet the board entry's Expected (the deploy releases the commit it built, or the Land row passes when a later landing's deploy covers its commit)?"
  - "Do the comments in tools/deploy (the `run` comment, doc.go, the `signRelease` stamp-mismatch refusal), the tests in tools/deploy and _lym/landing/summary.md describe the behaviour the code has now, and does each new or changed test fail when the behaviour it names is removed?"
---
