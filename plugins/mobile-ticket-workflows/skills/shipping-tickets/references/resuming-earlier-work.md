# Resuming earlier work

Read this only when Phase 1 step 0 finds earlier work on the ticket, or a status other than Open or To Do.

Never delete, reset or overwrite existing branches, worktrees, PRs, devices or evidence yourself.

Earlier work means work toward this ticket's own acceptance criteria or defect. A hit under the epic's, a sibling's or a linked ticket's key that does something else, or a PR that only cites this key (for example the test PR that found a bug), is not earlier work: mention it in one line and carry on without the resume question.

## The message to the user

Send one message that:
1. Lists what exists: status, branches (and how far behind `origin/main`), worktrees, PRs with their check status, evidence folder contents, devices.
2. Maps it to the phases: plan, code, review, QA evidence, PRs, Jira comment, status.
3. Names the phase you would resume at: the earliest one whose required output is missing.
4. Asks: continue from it, or start clean?
5. Asks about each existing worktree and device: is it free to use?

Setup (Phase 1 step 3) waits for the answer. Reading (Phase 2) does not.

## When the ticket is already finished or parked

Status Dev Complete, Ready For QA or Done, or every PR merged with nothing missing: there is no phase to resume. Do not transition, set up, re-plan or re-review merged work. Send the message above, say "I see nothing to resume", and ask what the user wants: nothing, a regression or QA failure to look at (name any QA-failed comment and the ticket it points to, and any gap in the earlier evidence such as blocked QA cases, duplicated comments or stale labels; report these, do not fix them), or follow-on work and whether that belongs under this key or a new ticket. Then stop until they answer.

Status Blocked (this paragraph applies even when earlier PRs are merged): read the ticket, its comments and each linked page with its comments and latest version, enough to say who blocked it and why and what has changed since (for example an answer that has arrived). Ask whether to unblock, and if follow-on work is now possible, whether it belongs under this key or a new ticket. Never unblock it yourself. Then stop until they answer.

If the user asks for more work on a finished ticket, each transition needs their explicit word, because it moves the ticket backwards.

## Work that is not under this key

- **Merged PRs** (under this key, a sub-task, a sibling or the epic): that part is done. Do not redo it. New work goes on a new branch from `origin/main`; if the old worktree still holds the `<repo>-<key>` name, ask whether it can be removed, or use a suffix.
- **Uncommitted code for this ticket in another ticket's worktree:** list the files. Never commit, stash, move or edit there. Ask whether this ticket should be stacked on that branch, wait for it to merge, or start separately. A "read by ref" does not see uncommitted code; read the working files, read-only.
- **This ticket depends on unmerged sibling work:** ask which branch to base on. Do not choose `origin/main` or the sibling branch yourself.
- **Existing PRs that are not drafts:** leave their state alone; push to their branches only after the user confirms.

## Rules while continuing

- **Approvals do not carry over.** Every gate is asked again in this session, showing the existing output (for example the existing evidence) rather than redoing it.
- **Reuse output, redo what has no record.** Existing code and device proofs can be reused. A phase with no record of its output (no review findings, no "Worth your eye" list, no plan) is done again.
- **Worktrees.** A branch already checked out elsewhere: use that worktree only after the user confirms it is free. Never add a second worktree for the same branch. Not free, or no answer: read the branch by ref only (`git diff origin/main...<branch>`) and wait.
- **Devices.** A simulator or emulator left by an earlier session of this ticket: reuse it only after the user confirms it is free, then write the lock. Otherwise create new ones with a suffix (`-2`).
- **Open PRs.** They do not make the ticket Dev Complete. That still needs this session's evidence approval and the Jira evidence comment. Push to the existing branches; do not open second PRs.
- **Failing checks** on an existing PR that need a GitHub write to clear (a label, a re-run): report them to the user; do not change the PR yourself.
- **Cleanup at the end:** remove only what this session created or was told to take over. Ask before removing anything that predates the session.
