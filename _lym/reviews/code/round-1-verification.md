---
round: 1
entries:
  - key: prime-exclude-assertion-satisfied-by-anchored-lines
    status: closed
    finding: F1
    reason: "ff1c96818: RenderSeedsAndWritesThePrime now requires a whole trimmed line equal to /<name> for each excludedPaths entry, error text kept, so the /backend/<path> lines no longer satisfy it"
---
