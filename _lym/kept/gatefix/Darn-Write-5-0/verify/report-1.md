The verify command failed with exit code 1.

Full log: /home/knatte/Code/loomyard-LYMHUB/tent-out-1-exits/.lym/verify/verify-1.log

Failures:

github.com/Knatte18/loomyard/internal/landingshed.TestPRReview_Wait/AHeadMovedAfterTheEntryPollIsNotGatedWhenTheForcedPollReadsItMerged:
internal/landingshed/prreview_wait_test.go:943: Call() reason "the PR-Review session could not be started: shuttle: add strand: list panes: tmuxrec: recording session-start-stop holds no answer to tmux list-windows -t =pr-session -F #{window_id} #{?#{@lym_strands},1,0} after call 19; way forward...
internal/landingshed/prreview_wait_test.go:943: Call() reason "the PR-Review session could not be started: shuttle: add strand: list panes: tmuxrec: recording session-start-stop holds no answer to tmux list-windows -t =pr-session -F #{window_id} #{?#{@lym_strands},1,0} after call 19; way forward...
internal/landingshed/prreview_wait_test.go:943: Call() reason "the PR-Review session could not be started: shuttle: add strand: list panes: tmuxrec: recording session-start-stop holds no answer to tmux list-windows -t =pr-session -F #{window_id} #{?#{@lym_strands},1,0} after call 19; way forward...
internal/landingshed/prreview_wait_test.go:982: wait marks = []; want the mark set at the start and cleared on the way out
internal/landingshed/prreview_session_test.go:99: recording session-start-stop holds no answer to ["tmux set-option -g status-format[2] #[list=on align=left]#[list=left-marker]<#[list=right-marker]>#[list=on]#[range=user|follow #{?#{!=:#{@lym_follow},off},bg=green fg=black bold,bg=colour236 fg=w...
ym_autonomy_state}},bg=green fg=black bold,bg=colour236 fg=white}] halts #[norange list=on default] #[range=user|autonomy-full #{?#{m:*autonomy-full*,#{@lym_autonomy_state}},bg=red fg=white bold,bg=colour236 fg=white}] full #[norange list=on default] ,}#{?#{||:#{m:*tenting-on*,#{@lym_tenting_sta...
-option -t =pr-session: status-position bottom" "tmux set-option -t =pr-session: @lym_buttons_plain  ; set-option -t =pr-session: @lym_buttons_agent  ; set-option -t =pr-session: @lym_button_spec  ; set-option -t =pr-session: @lym_button_dir  ; set-option -t =pr-session: @lym_orch_dir " "tmux se...
indow_id},}},select-window -t #{W:#{?#{@lym_strands},#{window_id},}},}\"" "tmux bind-key -n M-Down set-option @lym_follow off \\; next-window \\; if-shell -F -t : #{@lym_hidden} select-window -t :^" "tmux bind-key -n MouseDown1Status if-shell -F #{==:#{mouse_status_range},shell} set-option @lym_...

github.com/Knatte18/loomyard/internal/landingshed.TestPRReview_Wait/ContinueOnAClosedPullRequestAtTheGatedHeadIsDoneAndRecordsIt:
internal/landingshed/prreview_wait_test.go:936: Call() = "stuck", halt true; want "done", halt false (reason "the PR-Review session could not be started: shuttle: add strand: list panes: tmuxrec: recording session-start-stop holds no answer to tmux list-windows -t =pr-session -F #{window_id} #{?...
internal/landingshed/prreview_wait_test.go:965: record mismatch (-want +got):
pullrequest.Record{
... // 5 ignored and 6 identical fields
Continue:    true,
- 	ReviewEnded: true,
+ 	ReviewEnded: false,
}

github.com/Knatte18/loomyard/internal/landingshed.TestPRReview_Wait/ContinueOnAClosedPullRequestWithAnUngatedCleanHeadGatesItFirst:
internal/landingshed/prreview_wait_test.go:936: Call() = "stuck", halt true; want "done", halt false (reason "the PR-Review session could not be started: shuttle: add strand: list panes: tmuxrec: recording session-start-stop holds no answer to tmux list-windows -t =pr-session -F #{window_id} #{?...
internal/landingshed/prreview_wait_test.go:957: pushed 0 times ([]); want 1
internal/landingshed/prreview_wait_test.go:965: record mismatch (-want +got):
pullrequest.Record{
... // 2 identical fields
Base:       "",
Head:       "",
- 	GatedHead:  "h2",

github.com/Knatte18/loomyard/internal/landingshed.TestPRReview_Wait/ContinueOnAClosedPullRequestOnADirtyTreeKeepsWaiting:
internal/landingshed/prreview_wait_test.go:925: Call() error = <nil>; want one wrapping context canceled
internal/landingshed/prreview_session_test.go:99: recording session-start-stop holds no answer to ["tmux set-option -g status-format[2] #[list=on align=left]#[list=left-marker]<#[list=right-marker]>#[list=on]#[range=user|follow #{?#{!=:#{@lym_follow},off},bg=green fg=black bold,bg=colour236 fg=w...
ym_autonomy_state}},bg=green fg=black bold,bg=colour236 fg=white}] halts #[norange list=on default] #[range=user|autonomy-full #{?#{m:*autonomy-full*,#{@lym_autonomy_state}},bg=red fg=white bold,bg=colour236 fg=white}] full #[norange list=on default] ,}#{?#{||:#{m:*tenting-on*,#{@lym_tenting_sta...
-option -t =pr-session: status-position bottom" "tmux set-option -t =pr-session: @lym_buttons_plain  ; set-option -t =pr-session: @lym_buttons_agent  ; set-option -t =pr-session: @lym_button_spec  ; set-option -t =pr-session: @lym_button_dir  ; set-option -t =pr-session: @lym_orch_dir " "tmux se...
indow_id},}},select-window -t #{W:#{?#{@lym_strands},#{window_id},}},}\"" "tmux bind-key -n M-Down set-option @lym_follow off \\; next-window \\; if-shell -F -t : #{@lym_hidden} select-window -t :^" "tmux bind-key -n MouseDown1Status if-shell -F #{==:#{mouse_status_range},shell} set-option @lym_...

github.com/Knatte18/loomyard/internal/landingshed.TestPRReview_Wait/ContinueOnAnOpenPullRequestAtTheGatedHeadRecordsTheEndingLeavesItOpenAndIsDone:
internal/landingshed/prreview_wait_test.go:936: Call() = "stuck", halt true; want "done", halt false (reason "the PR-Review session could not be started: shuttle: add strand: list panes: tmuxrec: recording session-start-stop holds no answer to tmux list-windows -t =pr-session -F #{window_id} #{?...
internal/landingshed/prreview_wait_test.go:965: record mismatch (-want +got):
pullrequest.Record{
... // 5 ignored and 6 identical fields
Continue:    true,
- 	ReviewEnded: true,
+ 	ReviewEnded: false,
}

github.com/Knatte18/loomyard/internal/landingshed.TestPRReview_Wait/ContinueOnAnOpenPullRequestAtAnUngatedCleanHeadGatesItAndEndsTheReview:
internal/landingshed/prreview_wait_test.go:936: Call() = "stuck", halt true; want "done", halt false (reason "the PR-Review session could not be started: shuttle: add strand: list panes: tmuxrec: recording session-start-stop holds no answer to tmux list-windows -t =pr-session -F #{window_id} #{?...
internal/landingshed/prreview_wait_test.go:957: pushed 0 times ([]); want 1
internal/landingshed/prreview_wait_test.go:965: record mismatch (-want +got):
pullrequest.Record{
... // 2 identical fields
Base:       "main",
Head:       "task",
- 	GatedHead:  "h2",

github.com/Knatte18/loomyard/internal/landingshed.TestPRReview_Wait/ContinueOnADirtyTreeKeepsWaitingWithOneStatusCallInTheFirstMinute:
internal/landingshed/prreview_wait_test.go:925: Call() error = <nil>; want one wrapping context canceled
internal/landingshed/prreview_session_test.go:99: recording session-start-stop holds no answer to ["tmux set-option -g status-format[2] #[list=on align=left]#[list=left-marker]<#[list=right-marker]>#[list=on]#[range=user|follow #{?#{!=:#{@lym_follow},off},bg=green fg=black bold,bg=colour236 fg=w...
ym_autonomy_state}},bg=green fg=black bold,bg=colour236 fg=white}] halts #[norange list=on default] #[range=user|autonomy-full #{?#{m:*autonomy-full*,#{@lym_autonomy_state}},bg=red fg=white bold,bg=colour236 fg=white}] full #[norange list=on default] ,}#{?#{||:#{m:*tenting-on*,#{@lym_tenting_sta...
-option -t =pr-session: status-position bottom" "tmux set-option -t =pr-session: @lym_buttons_plain  ; set-option -t =pr-session: @lym_buttons_agent  ; set-option -t =pr-session: @lym_button_spec  ; set-option -t =pr-session: @lym_button_dir  ; set-option -t =pr-session: @lym_orch_dir " "tmux se...
indow_id},}},select-window -t #{W:#{?#{@lym_strands},#{window_id},}},}\"" "tmux bind-key -n M-Down set-option @lym_follow off \\; next-window \\; if-shell -F -t : #{@lym_hidden} select-window -t :^" "tmux bind-key -n MouseDown1Status if-shell -F #{==:#{mouse_status_range},shell} set-option @lym_...

More failures are in the full log.

gate test: failed runs: tier1 (exit 1); the exit code is tier1's
