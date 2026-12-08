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
| Feature, story, extension | **Both iOS and Android** | Read everything, then brainstorm the plan (below) |
| Bug, QA defect | The affected platform, with a check of the other | Read `references/bug-tickets.md` at Phase 2 and follow it instead; it also adjusts Phases 4, 6, 8 and 9 |

**References are loaded per phase.** A phase that says "Read `references/...` first" means read that file when you reach the phase, not earlier, and do not start the phase without it. Exact accounts, paths and credentials live in the platform repos' memory, not in this skill.

**Dry run:** if the user says "dry run", do every read, make no external write (Jira, GitHub, push, devices), and list each write you would have made. The current-behaviour trace is code-reading only.

## Standing permissions and gates

Already approved; do them without asking:
- Move the ticket to **In Progress** at the start, when its status is Open or To Do and it is assigned to the user.
- Move it to **Dev Complete** (also shown as Development Complete; use the transition the ticket offers) at Phase 9, after this session's evidence approval, with both draft PRs open and the Jira evidence comment posted.
- Fix review findings that are in scope **and** caused by our change.
- Small, obviously correct fixes inside the feature.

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

The only Jira writes are the two transitions, the size, and the two approved comments (the evidence comment includes its screenshot attachments). Never reply to other people on the ticket yourself; tell the user they asked.

## Phases

### 1. Start
**In parallel, in the first message after fetching the issue:** the earlier-work search (step 0), the size read (step 2), and Phase 2's reading. As soon as step 3 creates a worktree, start its first build in the background. Nothing in Phase 1 waits on anything else unless a step says so.

0. Check for earlier work, after `git fetch origin` in each repo. Search every spelling of the key (`HD-1234`, `hd-1234`, `hd1234`) and also the keys of its sub-tasks, its linked tickets, its parent epic and any ticket its description names as a dependency:
   - ticket status, assignee and size;
   - branches, PRs in any state (open, merged, closed) and every path in `git worktree list`, wherever it lives;
   - uncommitted and untracked files in other worktrees that mention the key or the feature's own terms (`git -C <worktree> status --short`, then grep those files);
   - evidence folders, build folders, simulators and emulators named after the key.

   If anything exists, or the status is not Open or To Do, read `references/resuming-earlier-work.md` and follow it. Step 3 waits for the user's answer; Phase 2 does not, unless that reference says the ticket is finished or parked, in which case everything waits.
1. Transition the ticket to In Progress only from Open or To Do, and only when it is assigned to the user. Any other status or assignee is the "Status or assignee" gate: say what you found and ask. Transitions go one hop at a time (Open → To Do → In Progress); use the hop ids saved in repo memory, or list the transitions once and save them there.
2. T-shirt size: the field is "Tshirt Size" (`customfield_10105`; it is returned only when set). Already set: say the value and do not ask. Empty: ask the user and keep working while you wait. Still unanswered at the evidence gate: ask again there.
3. Read `references/workspace-and-builds.md` and `references/devices.md`, then set up one worktree per app repo and **one simulator and one emulator for this ticket**, locked before first use. Bug ticket: only the affected platform's worktree and device; create the device after the bug sheet, sized to the ticket's environment. Never the main checkout, and no code reading in whatever checkout the session started in. Start the first build in the background as soon as the worktree exists. Never a device you did not create, even an idle one.

### 2. Read everything (feature)
Read `references/reading-and-requirements.md` first. Read in full, in parallel: the ticket, every ticket comment, the PRD, every PRD page comment, each linked Confluence page and its comments, the designs. Output: the requirements sheet (acceptance criteria with sources, reconciliations, open product points). Open product points are never yours to decide. If the code on `origin/main` already meets every acceptance criterion, stop and tell the user; do not invent work.

### 3. Brainstorm the plan (feature)
Read `references/planning.md` first. **REQUIRED SUB-SKILL:** invoke `superpowers:brainstorming` with the requirements sheet. The plan must contain five sections: current behaviour (traced on one platform with temporary logs), QA test plan (acceptance criteria plus blast radius), implementation split for parallel work, scoped accessibility ids, flagged product decisions. Its approval step is the "Design and plan" gate.

### 4. Build
- Maximise parallel work: shared (KMP) code first when both apps depend on it, then iOS and Android in parallel subagents with disjoint files. Only sequence work that truly depends on earlier work.
- Stay inside the ticket's scope. Commit locally as you go; push nothing.
- Remove every temporary log before review (`grep -r "<KEY>-TMP"` returns nothing).
- A requirement you discover you missed (for example an overlooked comment) is fixed, not negotiated: correct it on both platforms, re-run review and the affected QA cases, and tell the user.

### 5. Code review (blocks QA and PRs)
Per repo touched, in parallel: an Opus subagent (`model: "opus"`) runs the `code-review` skill at **medium** on the worktree diff.

| Finding | Action |
|---|---|
| In scope and caused by our change | Fix it, no question |
| Pre-existing (code we did not change, even if our change makes it easier to hit), or outside the ticket | Ask the user first: fix here, or follow-up ticket. QA proceeds while you wait |

Re-run the affected tests after fixes.

### 6. QA run
Read `references/qa-and-evidence.md` first; it covers Phases 6-8. After review fixes, per platform in parallel: a Sonnet QA agent reads the QA checklist and drives the locked device through **Maestro**, with a screenshot per case and a short recording per flow. Output: the AC matrix. A case passes only with a device run; "unit tests cover it" is not a device pass.

### 7. Independent evidence review
A fresh agent that has not seen the code checks **everything on screen** in the screenshots and recording frames, not only the feature and the happy path. Output: a list titled "Worth your eye".

### 8. Evidence gate
Publish one private Claude Artifact with the evidence, send the link, and **wait for approval**. Report once, when both platforms are complete. Nothing is pushed, opened or cleaned up before approval.

### 9. Ship (after approval only)
Read `references/shipping.md` first. Push and open a **draft** PR per repo; post the Jira evidence comment (HTML table plus PR links); transition to Dev Complete; clean up worktrees, devices and lock.

### 10. Retro
Tell the user, in at most five lines, the biggest avoidable time losses with minutes, each with its fix. Save the app-specific fixes to repo memory yourself (accounts, flow paths, transition ids). Changes to this skill: propose them to the user; never edit the plugin's cached files.

## Common mistakes

| Thought | Reality |
|---|---|
| "I know this phase, skip its reference" | The reference holds the rules that were learned the hard way. Read it when the phase starts. |
| "I'll ask before moving the ticket" | From Open or To Do on the user's own ticket, In Progress is a standing instruction; so is Dev Complete at Phase 9. |
| "The skill says move it to In Progress" | Not from Blocked, Dev Complete, Ready For QA or Done, and not on someone else's ticket. Ask. |
| "No branch has the key, so nothing was started" | Work lands under sub-task, sibling and epic keys, and sits uncommitted in other worktrees. Search them. |
| "Size is empty in my head, ask" | Read the field first; a set size is not asked again. |
| "Suggest size M" | Ask; the user picks. |
| "A short inline plan is enough" | Feature: brainstorming skill, with all five plan sections. Bug: systematic-debugging and the fix plan. |
| "QA already attached the before shots" | Reproduce it yourself anyway, with logs unless the code proves it is purely visual. |
| "A screenshot test reproduces it, no device needed" | Reproduce on a device matched to the ticket's environment. |
| "The ticket says the other platform is fine" | Verify it. |
| "Reusing the shared style keeps English identical" | Prove it before any device run: render or snapshot the old against the new, and put how in the fix plan. |
| "The API says no consent, so this account shows the button" | Read the code condition that shows the element, then match accounts to it. |
| "The agent knows which screen to reach" | Brief it with the account order, reusable login and language flows, and how to open the screen. |
| "Review after QA" | Review first; QA runs on the reviewed code. |
| "They are only drafts" | Nothing is pushed or opened before evidence approval. |
| "The PRs are already open, so it is Dev Complete" | Only after this session's evidence approval and the Jira comment. |
| "Keep the worktrees and devices for review fixes" | Remove the ones this session owns. A worktree is recreated in a minute. |
| "Status → In Review" | The status is Dev Complete. |
| "Reasonable default for the unanswered case" | Flag it; draft the question for the ticket owner and show it to the user. |
| "KMP is merged, I'll bump the pins" | Marking ready, merging and pin updates happen only on the user's word. |
| "That simulator is idle" | Another session owns it. Create and lock your own. |
