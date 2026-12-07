---
round: 2
focus:
  - "internal/farmlisten/testdata/npmlock/ and the tests of internal/farmlisten: does the recorded package-lock.json meet PATTERN-test-stand-ins, with a contract test that drives real npm and compares what lym reads with the recording, a sources file of the form of internal/gatecli/testdata/junit/sources.txt, and the recorded project committed so it can be recorded again?"
  - "internal/farmlisten/npmlock_test.go#TestNPMLockTarballs: the record's acceptance criterion names esbuild and rollup entries; which platform packages does the test pin, and does the record or a ruling accept that?"
  - "internal/farmlisten/dependencies.go (fetchFile, writeWhole) and internal/farmlisten/npmlock.go (npmPlatformList, hubNodeArch): do fetch errors name the file and source, and is the platform selection right for null lists and Node's architecture names, with the uv-lock fetch unchanged in behaviour?"
---
