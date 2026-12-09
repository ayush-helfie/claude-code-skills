# Resuming earlier work

Only when Phase 1 step 0 finds earlier work or a status other than Open/To Do.

Never delete, reset or overwrite existing branches, worktrees, PRs, devices or evidence.

Earlier work = work toward this ticket's own ACs or defect. A hit under an epic, sibling or linked key that does something else, or a PR that only cites this key, isn't: mention it in one line and carry on.

## The message to the user
One message that:
1. Lists what exists: status, branches (and how far behind `origin/main`), worktrees, PRs with check status, evidence, devices.
2. Maps it to phases: plan, code, review, QA evidence, PRs, Jira comment, status.
3. Names the resume phase: the earliest with missing output.
4. Asks: continue, or start clean?
5. Asks whether each existing worktree and device is free.

Setup waits for the answer; reading doesn't.

## Finished or parked
- **Dev Complete, Ready For QA, Done, or all PRs merged with nothing missing:** nothing to resume. Don't transition, set up, re-plan or re-review. Send the message, say "I see nothing to resume", and ask: nothing, a regression or QA failure (name QA-failed comments and their tickets, and gaps such as blocked cases, duplicate comments, stale labels; report, don't fix), or follow-on work (this key or a new ticket?). Stop until answered.
- **Blocked** (even with merged PRs): read the ticket, comments and linked pages with comments and latest versions enough to say who blocked it, why, and what changed since. Ask whether to unblock and, if follow-on work is possible, under which key. Never unblock yourself. Stop until answered.
- More work on a finished ticket: every transition needs the user's explicit word (it moves backwards).

## Work not under this key
- **Merged PRs** (this key, sub-task, sibling, epic): done; don't redo. New work on a new branch from `origin/main`; if the old worktree holds `<repo>-<key>`, ask to remove it or use a suffix.
- **Uncommitted code for this ticket in another worktree:** list the files; never commit, stash, move or edit there. Ask: stack on that branch, wait for merge, or start separately. Read the working files read-only (a ref read misses uncommitted code).
- **Depends on unmerged sibling work:** ask which branch to base on; don't pick `origin/main` or the sibling branch yourself.
- **Non-draft PRs:** leave their state; push only after the user confirms.

## While continuing
- Ask every gate again, showing the existing output instead of redoing it.
- Reuse existing code and device proofs; redo any phase with no recorded output (no findings, no "Worth your eye", no plan).
- A branch checked out elsewhere: use that worktree only once the user confirms it's free; never a second worktree for it. Otherwise read by ref (`git diff origin/main...<branch>`) and wait.
- A device from an earlier session of this ticket: reuse only once confirmed free, then lock it; else create new ones with a `-2` suffix.
- Push to existing PR branches; never open second PRs.
- Failing checks needing a GitHub write (label, re-run): report, don't change the PR.
- Clean up only what this session created or was handed; ask about anything older.
