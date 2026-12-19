---
round: 1
entries:
  - key: kernel-release-recording-no-contract-test
    status: closed
    finding: F2
    reason: "346c86deb adds the KernelRelease subtest to TestProbeReadersMatchThisHostsTables (one line, the recording's field count, ReadKernelRelease returns that line) and names the release in its doc comment; tier 1 of ./lymnet/farmserve passes at HEAD"
---
