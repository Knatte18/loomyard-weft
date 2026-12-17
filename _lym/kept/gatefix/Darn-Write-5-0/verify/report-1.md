The verify command failed with exit code 1.

Full log: /home/knatte/Code/loomyard-LYMHUB/step-loops-sigterm-unrecorded/.lym/verify/verify-1.log

Failures:

github.com/Knatte18/loomyard/internal/runproc.TestEnd/a_recorded_leader_ends_with_one_group_signal:
internal/runproc/end_test.go:497: records with an end notice = []; want [10]

github.com/Knatte18/loomyard/internal/runproc.TestEnd/a_spared_role_is_left_alone_with_the_processes_below_it:
internal/runproc/end_test.go:497: records with an end notice = []; want [66]

github.com/Knatte18/loomyard/internal/runproc.TestEnd/the_caller_and_an_ancestor_of_it_are_not_signalled:
internal/runproc/end_test.go:497: records with an end notice = []; want [42]

gate test: failed runs: tier1 (exit 1); the exit code is tier1's
