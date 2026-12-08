---
round: 1
focus:
  - "internal/fabricengine/snapshotrecords.go RecordsArchiveTags: in a one-repository hub, where the records store keeps its tags under a namespace of its own, do the local listing, the ls-remote through remoteTagsUnder, the tag names compared between the two, and fabriclayout.ArchiveTagSlug all use the same name form?"
  - "RecordsArchiveTags against SlugRecordsTags and its helpers: does it match their handling of annotated or peeled tags, the no-origin case, a RemoteURL error other than a missing origin, locking around the fetch, and the depth argument passed to remoteTagsUnder?"
  - "RecordsArchiveTags fetch step: is one git fetch naming every origin-only SHA sound for a hub with a large archive (argument length, an origin that refuses a SHA, commits already held, partial or shallow stores), and what do the reports then do on failure?"
  - "Callers of reportengine.Open and readSlugFixers: which commands and automatic paths now reach the network and write objects, does any of them need to work offline or promise to be read-only, and can store housekeeping's pruning remove fetched commits while a report still reads them?"
  - "gatecli readSlugFixers with an empty or unmatched slugs list: does passing slugs... to a variadic that treats none as all keep the tally's earlier meaning?"
  - "Docs, help texts and comments that still say reports read only local tags or write nothing (reportengine, reportcli, gatecli, specs, PATTERN entries): do they agree with the new behaviour and with each other?"
  - "_lym/landing/summary.md: does the diff bear out each claim, including the remote-refs lock, the refs/lym/ namespace, the test description, and the Merge danger door and blast radius?"
---

Seeded from the decision record's `## Goal` and the committed diff; no round has been judged yet.
