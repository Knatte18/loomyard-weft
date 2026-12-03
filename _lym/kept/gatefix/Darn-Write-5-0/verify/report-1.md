The round added comment lines that wrap at a fixed column or reach 120 characters, so no test ran. Break each wrapped comment at sentence boundaries, one sentence per line, and split each over-long line at a clause boundary or rewrite it as shorter sentences:

internal/fabriccore/handover.go:209: wrapped break: // A branch holding another run's landing beyond the upstream is left alone, even one the pair's tip holds,
internal/fabriccore/landingreads.go:43: line length: // OtherRunLandings returns the SHAs of the commits whose landing trailer names a run other than slug, in the order of commits.
internal/fabricengine/remove.go:424: line length: // readOwnRecordsTip reads into facts the tip of the slug's own local records branch, when the pair stood on another's branch.
internal/fabricengine/snapshotread.go:96: wrapped break: // RepoHandles holds one repository handle per directory for a caller that makes many reads at one moment,
internal/fabriclayout/verbresults.go:497: wrapped break: // RemoveStepOwnSiblingBranch is the deletion of the local records branch of the slug's own code branch,
internal/fabriclayout/verbresults.go:552: wrapped break: // OwnBranch is the code branch made for the slug, set when the pair stood on a branch made for another slug,
internal/pairteardown/doc.go:129: wrapped break: // It reads them against one reading of the board's entries, the owners and this machine's name,
