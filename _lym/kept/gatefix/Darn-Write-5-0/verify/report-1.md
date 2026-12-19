The verify command failed with exit code 1.

Full log: /home/knatte/Code/loomyard-LYMHUB/git-reads-in-process/.lym/verify/verify-1.log

Failures:

github.com/Knatte18/loomyard/internal/gitrepo.TestMergePrimitives/Files_answers_as_git_does_for_plain_and_glob_pathspecs:
internal/gitrepo/merge_integration_test.go:256: write .scratch/inner.txt: open /srv/lf/eyww/tmp/lym-1001/rv0yh/TestMergePrimitives2460341702/001/.scratch/inner.txt: no such file or directory

github.com/Knatte18/loomyard/internal/fabricengine.TestTakeOverRun_LandsTheEntryOnATipPushedWhileItsPushWasRejected:
internal/fabricengine/broadmerge_test.go:655: origin's pair-weft has the parent ; want the last pushed commit "c65f6b0556a01f78ed087b6e236dbdca7c419d2a" under the entry
internal/fabricengine/broadmerge_test.go:655: origin's main-weft has the parent ; want the last pushed commit "01ff73efade8cd38a20085615d715e56f56f9a73" under the entry

gate test: failed runs: tier1 (exit 1); the exit code is tier1's
