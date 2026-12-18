No findings.

I checked the one set this fix could leave stale: other places that quote the after figures or call the measured tree "final".
A grep of the repository's `.md` and `.go` files for `4,720`, `9,300`, `final tree`, `fall of 321` and `684` found no other place quoting the fabriccli or battencli after figures.
The fixed places, `docs/research/test-git-call-sources.md:17-18` and `docs/research/README.md:579`, now name tree 9c7c8085e.
The grep did not cover `_lym/landing/summary.md`; the fixer edited it directly and `lym loom validate-description` passed.

Tool calls:
1. `grep -rnE "4,720|9,300|final tree|fall of 321|684"` over `*.md` and `*.go`, to see whether any other document repeated the after figures.

Throwaway repositories: none.
