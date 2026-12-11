The verify command failed with exit code 1.

Full log: /home/knatte/Code/loomyard-LYMHUB/tender-resume-hold-unlocked/.lym/verify/verify-1.log

Failures:

github.com/Knatte18/loomyard/internal/tenderengine.TestResume/an_adopt_hold_that_lands_after_a_hub-wide_resume_starts_keeps_the_bolt-hold_entry_its_adopt_wrote:
internal/tenderengine/resume_test.go:595: report {Resumed:[hub] Moved:[] Lines:[] NoLine:[] OrchLeftToWatcher:false Spawned:[pair:p1 prime-records board-sync] SpawnFailed:[]}, err <nil>, pushed [p1]; want the hub entry resumed alone and no pair pushed

gate test: failed runs: tier1 (exit 1); the exit code is tier1's
