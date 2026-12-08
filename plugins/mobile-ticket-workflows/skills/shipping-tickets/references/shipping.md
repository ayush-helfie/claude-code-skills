# Shipping

Read at the start of Phase 9, after the user has approved the evidence in this session.

## 1. Pull requests

- Push, then open one **draft** PR per ticket per repo touched. Never mark ready, never request reviewers. Work that belongs to another ticket goes to its own branch.
- Body: exactly the org template from `Helfie-Platform/.github` (`pull_request_template.md`): Ticket link, User-Facing Changes, Technical Changes, Feature Flags, Risks; "None" for empty sections. Fetch it with `gh api` before `gh pr create --draft --body`.
- Report PRs to the user as full plain URLs, never `[#123](...)`.
- Review findings outside the ticket: recommend a follow-up ticket; they enter this PR only when the user says "fix here".

### When `helfie-kmp` is touched

- Open all three PRs as drafts: KMP, iOS, Android. Each app PR's body links the KMP PR and says, under Risks, that it depends on that unreleased KMP change and that the KMP pin is not yet updated.
- The local-path KMP wiring used for building is never committed, so app PR CI may fail until the pin is updated. Say so in the PR body; do not work around it.
- The rest is the user's call, step by step: they mark the KMP PR ready and get it merged; only when they say so, update the KMP pin in both app PRs; they then get the app PRs merged. Never mark a PR ready, merge, cut a release or bump a pin on your own.

## 2. Jira evidence comment

- One comment in HTML (`addOrEditJiraIssueComment`, `contentFormat: "html"`): a table of AC × iOS × Android × evidence, then the draft PR links as full URLs.
- The Artifact is private, so the evidence column points at screenshots attached to the ticket, one per case that proves it.
- Attach with the connector's `uploadAttachmentToJiraIssue` (run the returned upload command, then call again with the `fileId`). Embed with a `media-single` figure carrying the `fileId`; do not also pass `inlineFileId`.
- Pass `commentId` to edit your own comment instead of adding a second. `acli` can list and delete duplicate attachments; it cannot upload.

## 3. Status

- Transition to Dev Complete (some views show it as Development Complete; use the transition the ticket offers). Transitions go one hop at a time: Open → To Do → In Progress → Dev Complete. Use the transition ids saved in repo memory; if none are saved, list the ticket's available transitions once, then save each hop's id there.

## 4. Cleanup

- Remove the worktrees this session created, shut down **and delete** the ticket's simulator and emulator, remove the lock file. Branches are pushed and evidence is in `evidence/<KEY>/`, so nothing is lost.
- Anything that predates this session and was not handed to you: ask before removing.
