---
name: shipping-tickets
description: Use when the user sends a Jira ticket link or a bare key such as HD-1234 for work in the iOS and Android apps — a new feature, story or extension of a feature, or a bug or QA defect — before reading code, reproducing, planning, or touching Jira.
---

# Shipping Tickets

## Overview

A ticket key on its own is the instruction to ship that ticket. Do not ask "shall I implement this?". Work the phases in order. Each phase has a required output; the next phase does not start without it.

Fetch the issue first. What the ticket describes picks the path; the Jira type is only the first hint. A Story that reports a defect (expected against actual, steps to reproduce, a QA or UAT finding) takes the bug path.

| Ticket type | Scope | Phases 2-3 |
|---|---|---|
| Feature, story, extension | **Both iOS and Android** | Read everything, then brainstorm the plan |
| Bug, QA defect | The affected platform, with a check of the other | Read `references/bug-tickets.md` at Phase 2 and follow it instead; it also adjusts Phases 4, 6, 8 and 9 |

Read each phase's reference when the phase starts, not earlier, and do not start the phase without it. Exact accounts, paths and credentials live in the platform repos' memory, not in this skill.

**Dry run:** if the user says "dry run", do every read, make no external write (Jira, GitHub, push, devices), and list each write you would have made. The current-behaviour trace is code-reading only.

## Standing permissions and gates

Already approved; do them without asking:
- Move the ticket to **In Progress** at the start, when its status is Open or To Do and it is assigned to the user.
- Move it to **Dev Complete** (or Development Complete, whichever transition the ticket offers; never "In Review") at Phase 9, only after this session's evidence approval, with the draft PRs open and the Jira evidence comment posted. Open PRs alone never make it Dev Complete.
- Fix review findings that are in scope **and** caused by our change, and small, obviously correct fixes inside the feature (for a bug, only on the cause).

These always wait for the user:

| Gate | What you show | What it unlocks |
|---|---|---|
| Earlier work found | What exists, mapped to phases | Continuing from it or starting clean |
| Status or assignee | Any status other than Open, To Do or In Progress (Blocked, Dev Complete, Ready For QA, Done...), or a ticket not assigned to the user | Any transition, and any work on it. Never move a ticket backwards or unblock it yourself |
| T-shirt size | The question "What T-shirt size?" (never suggest or set one yourself). Not asked when the field already has a value | Setting the size field |
| Design and plan | Feature: the brainstorming design, with reconciliations and open product points. Bug: the fix plan with the root cause | Implementation |
| Pre-existing review finding | The finding and the proposed fix | Touching code we did not change |
| Product question | The drafted Jira comment, with the @mention of the ticket owner visible | Posting it |
| Evidence | The evidence Artifact | Push, draft PRs, Jira evidence comment |

Silence is not approval. A deadline from someone else is not approval. Approvals from earlier sessions do not carry over. Gates that come up together can be asked in one message.

The only Jira writes are: the transitions above, the size, approved product-question comments, and one evidence comment per ticket with its screenshot attachments. Never reply to other people on the ticket yourself; tell the user they asked.

## Phases

### 1. Start
**In parallel, in the first message after fetching the issue:** the earlier-work search (step 0), the size read (step 2), and Phase 2's reading. Nothing in Phase 1 waits on anything else unless a step says so.

0. Check for earlier work, after `git fetch origin` in each repo. Search every spelling of the key (`HD-1234`, `hd-1234`, `hd1234`) and also the keys of its sub-tasks, its linked tickets, its parent epic and any ticket its description names as a dependency:
   - ticket status, assignee and size;
   - branches, PRs in any state (open, merged, closed) and every path in `git worktree list`, wherever it lives;
   - uncommitted and untracked files in other worktrees that mention the key or the feature's own terms (`git -C <worktree> status --short`, then grep those files);
   - evidence folders, build folders, simulators and emulators named after the key.

   If anything exists, or the status is not Open or To Do, read `references/resuming-earlier-work.md` and follow it. Step 3 waits for the user's answer; Phase 2 does not, unless that reference says the ticket is finished or parked, in which case everything waits.
1. Transition to In Progress only from Open or To Do, and only when the ticket is assigned to the user; anything else is the "Status or assignee" gate. Every transition goes one hop at a time (Open → To Do → In Progress → Dev Complete): use the hop ids saved in repo memory, or list the transitions once and save them there.
2. T-shirt size: the field is "Tshirt Size" (`customfield_10105`; it is returned only when set). Already set: say the value and do not ask. Empty: ask the user and keep working while you wait. Still unanswered at the evidence gate: ask again there.
3. Read `references/workspace-and-builds.md` and `references/devices.md`, then set up one worktree per app repo and **one simulator and one emulator for this ticket**, locked before first use. Bug ticket: only the affected platform's worktree and device; create the device after the bug sheet, sized to the ticket's environment. Never the main checkout, and no code reading in whatever checkout the session started in. Start the first build in the background as soon as the worktree exists. Never a device you did not create, even an idle one.

### 2. Read everything (feature)
Read `references/reading-and-requirements.md`. Output: the requirements sheet. If the code on `origin/main` already meets every acceptance criterion, stop and tell the user; do not invent work.

### 3. Brainstorm the plan (feature)
Read `references/planning.md`. **REQUIRED SUB-SKILL:** `superpowers:brainstorming` with the requirements sheet; the plan has all five sections from that reference. Its approval step is the "Design and plan" gate.

### 4. Build
- Shared (KMP) code first when both apps depend on it, then iOS and Android in parallel subagents with disjoint files. Only sequence work that truly depends on earlier work.
- Stay inside the ticket's scope. Commit locally as you go; push nothing.
- Remove every temporary log before review (`grep -r "<KEY>-TMP"` returns nothing).
- A requirement you discover you missed (for example an overlooked comment) is fixed, not negotiated: correct it on both platforms, re-run review and the affected QA cases, and tell the user.

### 5. Code review (before QA)
Per repo touched, in parallel: an Opus subagent (`model: "opus"`) runs the `code-review` skill at **medium** on the worktree diff. Fix findings that are in scope and caused by our change. A pre-existing finding (code we did not change, even if our change makes it easier to hit) or one outside the ticket goes to the user: fix here, or follow-up ticket; QA proceeds while you wait. Re-run the affected tests after fixes.

### 6-8. QA, evidence review, evidence gate
Read `references/qa-and-evidence.md`. Outputs: the AC matrix (a case passes only with a device run), the "Worth your eye" list from a fresh reviewer, and one private evidence Artifact. Send its link once both platforms are complete and **wait for approval**. Nothing is pushed, opened or cleaned up before it.

### 9. Ship (after approval only)
Read `references/shipping.md`: draft PRs, the Jira evidence comment, Dev Complete, cleanup.

### 10. Retro
Tell the user, in at most five lines, the biggest avoidable time losses with minutes, each with its fix. Save the app-specific fixes to repo memory yourself (accounts, flow paths, transition ids). Changes to this skill: propose them to the user; never edit the plugin's cached files.

## Common mistakes

| Thought | Reality |
|---|---|
| "I know this phase, skip its reference" | The reference holds the rules that were learned the hard way. Read it when the phase starts. |
| "No branch has the key, so nothing was started" | Work lands under sub-task, sibling and epic keys, and sits uncommitted in other worktrees. Search them. |
| "A short inline plan is enough" | Feature: brainstorming skill, with all five plan sections. Bug: systematic-debugging and the fix plan. |
| "Reasonable default for the unanswered case" | Flag it; draft the question for the ticket owner and show it to the user. |
| "They are only drafts" | Nothing is pushed or opened before evidence approval. |
| "KMP is merged, I'll bump the pins" | Marking ready, merging and pin updates happen only on the user's word. |
