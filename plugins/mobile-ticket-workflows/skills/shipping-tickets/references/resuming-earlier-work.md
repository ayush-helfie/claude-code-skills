# Resuming earlier work

Read this only when Phase 1 step 0 finds earlier work on the ticket.

Never delete, reset or overwrite existing branches, worktrees, PRs, devices or evidence yourself.

A PR in another repo that only cites the key (for example the test PR that found a bug) is not earlier work on the ticket. Mention it to the user in one line and carry on without the resume question.

## The message to the user

Send one message that:
1. Lists what exists: status, branches (and how far behind `origin/main`), worktrees, PRs with their check status, evidence folder contents, devices.
2. Maps it to the phases: plan, code, review, QA evidence, PRs, Jira comment, status.
3. Names the phase you would resume at: the earliest one whose required output is missing.
4. Asks: continue from it, or start clean?
5. Asks about each existing worktree and device: is it free to use?

Setup (Phase 1 step 3) waits for the answer. Reading (Phase 2) does not.

## Rules while continuing

- **Approvals do not carry over.** Every gate is asked again in this session, showing the existing output (for example the existing evidence) rather than redoing it.
- **Reuse output, redo what has no record.** Existing code and device proofs can be reused. A phase with no record of its output (no review findings, no "Worth your eye" list, no plan) is done again.
- **Worktrees.** A branch already checked out elsewhere: use that worktree only after the user confirms it is free. Never add a second worktree for the same branch. Not free, or no answer: read the branch by ref only (`git diff origin/main...<branch>`) and wait.
- **Devices.** A simulator or emulator left by an earlier session of this ticket: reuse it only after the user confirms it is free, then write the lock. Otherwise create new ones with a suffix (`-2`).
- **Open PRs.** They do not make the ticket Development Complete. That still needs this session's evidence approval and the Jira evidence comment. Push to the existing branches; do not open second PRs.
- **Failing checks** on an existing PR that need a GitHub write to clear (a label, a re-run): report them to the user; do not change the PR yourself.
- **Cleanup at the end:** remove only what this session created or was told to take over. Ask before removing anything that predates the session.
