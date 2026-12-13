The verify command failed with exit code 1.

Full log: /home/knatte/Code/loomyard-LYMHUB/remove-closed-area/.lym/verify/verify-1.log

Failures:

github.com/Knatte18/loomyard/cmd/lym.TestCLITree_EveryCommand/reed/bare:
cmd/lym/clitree_test.go:127: run([reed]): exit 1; want 0 for bare group listing; emitted an error envelope; want plain help text
output: {"error":"not a git repository","ok":false}
reed drives a per-hub tmux server that lays out one strand per pane for
this worktree's session: adding, removing, resuming, and attaching to
strands, plus rendering their layout on every mutation.
The tmux session is named after this worktree's directory, so that name must
carry none of ".", ":", "\" or any control character or invalid UTF-8 — tmux
silently rewrites all of these and would then create a session reed can never
address or tear down. Every reed verb refuses up front, naming the directory,
rather than booting substrate it cannot reach.
Usage:
lym reed [flags]
lym reed [command]
Available Commands:
add               add a new strand to the reed layout
attach            attach the operator's terminal to the reed session in place
button            run a clicked status-bar button of a tmux session
detach            detach every terminal attached to a worktree's reed session
down              kill this worktree's reed session and clear its strand state
follow            turn follow on for a tmux session and select its relevant window
list              list every strand in the hub with its full name, pane and title drift
remove            remove a strand from the reed layout
resume            replay stored commands for not-live strands
retile            put the hub's terminal windows back into tiles of their home desktops
status            show this worktree's tracked strands and their live/dead state
switch            switch a tmux client to the next or previous session of the server
up                boot the reed substrate (server + session) for this worktree
watchdog          run the blocking, single-instance, per-hub watchdog daemon
window            open a desktop terminal window attached to a worktree's reed session
Global Flags:
--envelope        print the full JSON envelope where an operator verb on a terminal prints its readable summary
-h, --help            help for this command
--json            print the command's help as structured JSON and exit 0; the command itself never runs
-v, --verbose count   increase log verbosity (-v info, -vv debug)
Use "lym reed [command] --help" for more information about a command.

github.com/Knatte18/loomyard/cmd/lym.TestCLITree_EveryCommand/reed/bogus:
cmd/lym/clitree_test.go:134: run([reed bogus]): envelope: more than one top-level document in "{\"error\":\"not a git repository\",\"ok\":false}\n{\"error\":\"unknown subcommand \\\"bogus\\\" for \\\"lym reed\\\"\",\"ok\":false}\n"
output: {"error":"not a git repository","ok":false}
{"error":"unknown subcommand \"bogus\" for \"lym reed\"","ok":false}

github.com/Knatte18/loomyard/internal/loomcli.TestWire_EverySeamFilled:
internal/loomcli/wiring_seams_test.go:256: intentionallyNil lists c.env.Land.RecordAreaDeploy but wire() now fills it; remove the entry

github.com/Knatte18/loomyard/internal/reedcli.TestCommand_AttachAndUp_RefuseFabricCheckouts/AttachInBolt:

gate test: failed runs: tier1 (exit 1); the exit code is tier1's
