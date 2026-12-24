```yaml
lens: fix-code-consistency
outcome: reported
```

Task: consistency check of the round-1 fix change set against its siblings, docs and finding sets.

**Finding sets left unchecked:** none. F4 is `decision`-class and was not fixed.

**Findings**

- **LOW**: the F3 text in `contracts/specs/loom-status-spec.md`, in the `waiting` section. The new held-landing sentences sit between the parent lock rendering and its "Its elapsed is measured from the record's start."
  - The order is now: "A parent lock wait renders …", then "A held landing renders … where `<holder>` is …", then "Its elapsed is measured from the record's start."
  - "Its" now reads as the held landing only, so the parent lock wait seems to have no stated elapsed origin. Moving the elapsed sentence up, or saying it covers both waits, fixes it.

I found no other disagreement:
- **F1:** the other readers of the holds (`internal/loomcli/landinggather.go:45` and `internal/battencli/dobbyreadrules.go:57`) only decide whether to wait for or report a held run. Neither lands one.
- **F7:** both refusal messages changed.
- **F8:** I found no second copy of the pause help.
- **F6 split:** nothing I searched cites the moved code by its old file.

**Tool calls**
1. `git grep` for the pause-ended wait wording: the pathspec was rejected, so it returned nothing. My context lacked docs and help outside the files read.
2. `git grep` for the refusal text, the moved functions and the failed outcome: my context had no repository-wide view. The output was too large and only previewed.
3. `git grep` over contracts, docs and help for held-landing and parent lock wording: redid call 1.
4. A narrower rerun of call 2 without tests and research docs: the preview of call 2 was unusable.
5. `git grep` of `internal/landingshed/doc.go` and sibling help: my context had not shown the package doc. Only its held-landing paragraph appeared in the preview.
6. `git grep` for readers of the holds and twins of the pause help: my context showed only the landing's own reader.
