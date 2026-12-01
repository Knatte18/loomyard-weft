# gate: failure report cuts the findings list at seven lines

`gate-report-cuts-findings` · Note · bug, gate

Imported from [issue #338](https://github.com/Knatte18/loomyard/issues/338).

**What happened:** a gate run failed, and its failure report cut the list of findings at seven lines.
The remaining findings (broken links) showed only after a second gate run.

**Why it is abnormal:** an agent fixes what the report shows, so a cut list costs one extra gate run per hidden batch of findings.

**What to do:** print every finding, or state how many were cut and name where the full list is.

Provenance: task `fabric-core-add-clone`, notes `03-fabric-test-imports.md`.
