---
verdict: APPROVED
prior:
  - id: F1
    status: resolved
    answer: "Commit 08b36acaa is a new commit, not an amend, whose Root-Cause trailer names lym.test's own 3032-3055 MB and the Go link process's 646-659 MB as about 3.7 GB of the 4168-4209 MB tree that passed 4096 MB, and claims no memory bound. Ruling arbiter-r2-c37209 records that this trailer meets ruling arbiter-r1-4d1253."
---

No findings this round.

The review range `d9c0253a0f76392a3d08777852d448bfb1adb851..HEAD` holds four commits:
cf9a7794, 1e0661ed, 53948e18 and 08b36acaa.
Its net diff is the one hunk pair in `cmd/lym/csharpfixtures_integration_test.go`:
`-maxcpucount:1` on the `dotnet build` call and `DOTNET_gcServer=0` in `runDotnet`'s environment, with a three-line comment.
Commit 08b36acaa changes no file, so the round's changes file is empty, and an incremental round raises no new finding outside a changed hunk.

## Focus checks

First directive, the Root-Cause trailer.
08b36acaa is a new commit after 53948e18, and its `Root-Cause:` trailer names the cmd/lym test binary lym.test's own memory plus a Go link process it starts as the bulk of the tree that passed the limit.
Its body states that the commit claims no memory bound.
Ruling arbiter-r2-c37209 records that this trailer meets ruling arbiter-r1-4d1253, so F1 is resolved.
cf9a7794's processor-count trailer stays in history; the ruling asked for a new commit rather than an amend, so that commit is no finding.

Second directive, the figures.
I read the memory guard's kill lines in the three named logs:

- 20261214T074050Z-tier1-4126245.log: tree 4190 MB, binary 3047 MB, 8 children 1142 MB, link 646, dotnet 176, csc 97.
- 20261214T074914Z-tier1-100817.log: tree 4168 MB, binary 3032 MB, 8 children 1135 MB, link 659, dotnet 176, csc 113.
- 20261214T113545Z-tier1-2645478.log: tree 4209 MB, binary 3055 MB, 8 children 1154 MB, link 659, dotnet 176, csc 95.

Every figure in 08b36acaa's message falls in these ranges:
lym.test 3032-3055 MB, link 646-659 MB, tree 4168-4209 MB, dotnet 176 MB, csc 95-113 MB.
"About 3.7 GB" matches the sum 3678-3714 MB.
`_lym/landing/summary.md` quotes the same ranges, plus the children's 1135-1154 MB, and agrees with the commit.
The local measurements (292-296 MB on a 12-processor host, 303 MB under `DOTNET_PROCESSOR_COUNT=128`) appear identically in the commit body and the summary.
The summary's account of that build names the two processes it started (`dotnet` and `csc`), so the figure shows that the command reached the compile path.

## Code check

The new comment says the SDK's csc runtimeconfig asks for the server collector.
The installed SDK's `csc.runtimeconfig.json` (/usr/lib/dotnet/sdk) sets `"System.GC.Server": true`, so the claim holds.
The comment claims no memory bound, as ruling arbiter-r1-4d1253 requires.
The two settings match the record's `No test seam` decision, which also covers the absence of a red-first test.

## Rejected

- The summary's line that `DOTNET_gcServer=0` saved about 3 MB on the 12-processor host gives no explicit before and after pair. It would be LOW at most, it sits in no changed hunk of this incremental round, and it is not raised.
