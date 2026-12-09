# Shipping

Phase 9, only after this session's evidence approval.

## 1. Pull requests
- Push and open one **draft** PR per ticket per repo. Never mark ready or request reviewers. Other tickets' work goes on their own branches.
- Body: exactly the `Helfie-Platform/.github` `pull_request_template.md` (Ticket link, User-Facing Changes, Technical Changes, Feature Flags, Risks; "None" if empty), fetched with `gh api`, then `gh pr create --draft --body`.
- Report PRs as full plain URLs, never `[#123](...)`.
- Out-of-ticket review findings: recommend a follow-up ticket; in this PR only if the user says "fix here".

**When `helfie-kmp` is touched:** three draft PRs (KMP, iOS, Android). Each app PR links the KMP PR and states under Risks that it depends on that unreleased change and the pin isn't updated, so CI may fail (the local-path wiring is never committed; don't work around it). Then the user marks KMP ready and merges it; only on their word, bump the pin in both app PRs. Never mark ready, merge, release or bump a pin yourself.

## 2. Jira evidence comment
- One HTML comment (`addOrEditJiraIssueComment`, `contentFormat: "html"`): AC × iOS × Android × evidence table, then the PR URLs.
- The Artifact is private, so the dev evidence is attached to the ticket: the screenshots covering every case and the trimmed recording of every flow (Phase 6 rules; no junk, no untrimmed recordings). Evidence cells name them.
- Attach via `uploadAttachmentToJiraIssue` (run the returned upload command, call again with the `fileId`); embed as a `media-single` figure with that `fileId`, without `inlineFileId`.
- Edit your own comment with `commentId` rather than adding another.

## 3. Status
Dev Complete, one hop at a time (SKILL.md Phase 1 step 1).

## 4. Cleanup
- Remove this session's worktrees, shut down **and delete** the ticket's simulator and emulator, remove the lock file.
- Ask before removing anything older than this session that wasn't handed to you.
