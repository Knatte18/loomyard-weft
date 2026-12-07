---
round: 1
focus:
  - "internal/farmlisten/node.go npmLauncherScript: does `bin=\"${0%/*}\"` find the distribution's bin in every way a farm run starts npm or npx (absolute path, PATH lookup, a link or farm-side wrapper to the program, a relative or bare `sh npm` start)? Read how internal/farmserve resolves and starts a toolchain's programs."
  - "The record asks that npm ci work on the farm: beyond loading npm's files, does anything npm starts during an install (lifecycle scripts, a nested npm or node call) get the distribution's node and npm from the environment a farm run is given?"
  - "internal/farmlisten/provision.go writeToolchainRoot: do the written programs keep the stream well formed for farmserve's extract (parent directory entries, entry order, mode applied on unpack, no path sent twice, including against carriedFiles), and are the write errors reported consistently with the sibling paths?"
  - "_lym/landing/summary.md `## Merge danger` and design claims: check against the code that no shipped language row names node-dist, that a farm is sent a distribution only when it lacks that version, and that the two-way door and `farmlisten` blast radius cover what the diff can break."
  - "internal/farmlisten/node_launch_linux_test.go against the test economy rule: what does it catch that the pinned script text in TestWriteToolchainRoot does not, and does its unpack helper duplicate an extract or test kit helper that already exists?"
---
