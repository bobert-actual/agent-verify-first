# Process refinements

Nine mechanisms proposed after a cluster of errors from one agent over about a day. They are ranked by prevention value over cost of adoption. Costs are estimates. The error classes:

| Class | What went wrong |
| --- | --- |
| 1 | A result was reported from a mid-run snapshot, not the final output |
| 2 | A tool was launched with parameters paraphrased from memory rather than from its own help |
| 3 | A parser fed a gate or rollback without ever being run on real output |
| 4 | A bulk edit clobbered unrelated lines |
| 5 | A symptom was prescribed a fix without reading the record that decides the cause (smart-home and media-server cases) |
| 6 | A heredoc was sent over SSH to a host whose login shell is `fish` |

Mapping: class 1 to #2, class 2 to #4, class 3 to #5, class 4 to #6, class 5 to #1, class 6 to #3. #7 is cross-cutting; #8 and #9 are about efficiency.

1. **Decisive-record gate** (classes 5, 1, 2). Before any diagnosis or fix advice, the message names the primary record and quotes the relevant lines (for example a service's unit file plus its journal, a launchd plist plus `launchctl print`, or a smart-home config's registry files). Any step touching auth, tokens or deletes carries a tag: "verified from <record>" or "theory". A "theory" step that touches auth or deletes gets no action wording; it is framed as a question to check first. Quote only non-secret keys from config, never token fields. Cost: about zero, a message template.
2. **Terminal-only result reads** (class 1). A result is stated only from the exit code plus the final output line or result file, both quoted. Anything read mid-run is labelled `PROGRESS` and has no verdict wording. If the process is still running, say "still running". Cost: about zero.
3. **Host-facts card plus an ssh-run wrapper** (class 6). One card per host: login shell, OS, sudo method, Python path, file-transfer limits. Check it before any remote command and cite it in the plan. A wrapper `ssh-run host script.sh` copies the script, then runs `ssh host bash /path/script.sh` (or `bash -s < script.sh`) so the login shell never parses the script. Optionally add a pre-send check that refuses any command matching `ssh .*<<`. Cost: card about 10 minutes; wrapper plus test 20 to 30 minutes, and it removes the class entirely.
4. **Launch preflight with parameter echo** (class 2). Paste the tool's own `--help` lines next to each chosen parameter, and run its dry run if there is one. Make harness preflights print resolved values (interpreter path, each term, ledger state, output paths) and abort if anything differs from the plan. Cost: habit about zero; harness echo 15 to 30 minutes, once.
5. **Parser on a sample, fail to UNKNOWN** (class 3). Capture the real output to a fixture file and run the parser against it before wiring it in. Assert exactly one match. Zero or several matches return `UNKNOWN`, which holds and alerts but never rolls back. Only a clear negative may trigger the destructive path. Keep the fixture beside the check as a regression test. Cost: 5 to 10 minutes per parser.
6. **Mapped bulk edits** (class 4). For any edit touching more than one file or occurrence, write an explicit old-to-new map (file, key, old, new) with an expected-count assertion that aborts on mismatch. Recompute hashes from the files, never copy them between entries. Review the post-edit diff and check that each changed line's key matches its map row. Cost: a small script, about 20 minutes, or a manual map plus diff, about 5 minutes per edit.
7. **Solo-fast tripwire** (cross-cutting). Before any message asking a human to act on a live system (sudo, auth, delete, restart), a two-minute self-check: is the record quoted (#1)? is each step tagged verified or theory? is the host card checked (#3)? is the rollback stated? is the command one copyable line? If any answer is no, route it to a second reader instead.
8. **Record-location cards** (efficiency). One short card per system type naming where its truth lives and the first-look command: smart-home config files, launchd plist and print, systemd unit and journal, media-server preferences, harness CLI help. This removes the "where do I look" step that pushes an agent toward theory.
9. **Caught-error ledger** (efficiency). One line per caught error in a notes file: date, class, what caught it, which mechanism above would have prevented it. A class that repeats gets its mechanism upgraded from habit to tooling.

## Existing safeguards worth keeping

- Hash-pinned, fail-closed installers. Strengthen: on mismatch, print the file name, expected hash and actual hash so diagnosis is one look.
- Byte-exact rollback. Strengthen: roll back only on a clear negative liveness result, never on parser ambiguity (#5).
- Harness preflights and argument validation. Strengthen with the parameter echo (#4).
- A second reader on installers and live changes. Read-only diagnostics that pass #1 need not wait for one, which keeps the process fast.

## Common thread

Items 1, 2, 4 and 5 all make the primary record visible in the message itself. If the quote isn't there, the claim isn't ready to send.
