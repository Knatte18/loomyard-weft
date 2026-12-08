The verify command failed with exit code 1.

Full log: /home/knatte/Code/loomyard-LYMHUB/drift-judge-guard-attribution/.lym/verify/verify-1.log

Failures:

github.com/Knatte18/loomyard/internal/driftengine.TestDriftVerify/a_change_the_judge_session_makes_stops_the_pass,_and_a_resume_stops_again_until_it_is_undone/AResumeOverASessionThatNeverReturnedNamesWhatWasRestored:
internal/driftengine/verify_test.go:2000: reason "gate did not pass after 3 attempts; findings: /tmp/lym-1000/r2jpi/TestDriftVerifya_change_the_judge_session_makes_stops_the_pass,1472361031/004/gate-findings.md" opens with the decision halt prefix = false; want true
internal/driftengine/verify_test.go:2000: reason "gate did not pass after 3 attempts; findings: /tmp/lym-1000/r2jpi/TestDriftVerifya_change_the_judge_session_makes_stops_the_pass,1472361031/004/gate-findings.md" does not name "the judge session changed what it may not"
internal/driftengine/verify_test.go:2002: guard halt <nil>; want the changes of both files and no time, since the judge's recorded end bounds the window

github.com/Knatte18/loomyard/internal/driftengine.TestDriftVerify/a_change_the_judge_session_makes_stops_the_pass,_and_a_resume_stops_again_until_it_is_undone/AnAddedUntrackedFile:
internal/driftengine/verify_test.go:1818: 2 judge runs after a resume with the edit still there; want the guard to stop it with no spawn

github.com/Knatte18/loomyard/internal/driftengine.TestDriftVerify/a_change_the_judge_session_makes_stops_the_pass,_and_a_resume_stops_again_until_it_is_undone/ATrackedFile:
internal/driftengine/verify_test.go:1818: 2 judge runs after a resume with the edit still there; want the guard to stop it with no spawn

github.com/Knatte18/loomyard/internal/driftengine.TestDriftVerify/a_change_the_judge_session_makes_stops_the_pass,_and_a_resume_stops_again_until_it_is_undone/ACommitOnTheRecordsSide:
internal/driftengine/verify_test.go:1818: 2 judge runs after a resume with the edit still there; want the guard to stop it with no spawn

github.com/Knatte18/loomyard/internal/driftengine.TestDriftVerify/a_session_an_earlier_entry_left_open/a_resume_whose_check_names_a_change_ends_the_window_there_unless_the_judge's_chair_is_live/NoLiveChairTellsALaterWriteAsAnotherProcesss:
internal/driftengine/verify_test.go:1741: reason "decision halt: the judge session changed what it may not: code: a.go was changed (modified at 2026-01-02T03:10:05Z, inside the judge session's window from 2026-01-02T03:04:05Z to 2026-01-02T03:04:05Z, so by the judge session or a process working ...

gate test: failed runs: tier1 (exit 1); the exit code is tier1's
