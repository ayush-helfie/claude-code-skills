---
name: shipping-tickets
description: Use when the user sends a Jira ticket link or a bare key such as HD-1234 for work in the iOS and Android apps — a new feature, story or extension of a feature, or a bug or QA defect — before reading code, reproducing, planning, or touching Jira.
---

# Shipping Tickets

## Overview

A ticket key on its own is the instruction to ship that ticket. Do not ask "shall I implement this?". Work the phases in order. Each phase has a required output; the next phase does not start without it.

Fetch the issue first. Its type picks the path:

| Ticket type | Scope | Phases 2-3 |
|---|---|---|
| Feature, story, extension | **Both iOS and Android** | Read everything, then brainstorm the plan (below) |
| Bug, QA defect | The affected platform, with a check of the other | Read `references/bug-tickets.md` at Phase 2 and follow it instead; it also adjusts Phases 4, 6, 8 and 9 |

**References are loaded per phase.** A phase that says "Read `references/...` first" means read that file when you reach the phase, not earlier, and do not start the phase without it. Exact accounts, paths and credentials live in the platform repos' memory, not in this skill.

**Dry run:** if the user says "dry run", do every read, make no external write (Jira, GitHub, push, devices), and list each write you would have made. The current-behaviour trace is code-reading only.

## Standing permissions and gates

Already approved; do them without asking:
- Move the ticket to **In Progress** at the start.
- Move it to **Development Complete** at Phase 9, after this session's evidence approval, with both draft PRs open and the Jira evidence comment posted.
- Fix review findings that are in scope **and** caused by our change.
- Small, obviously correct fixes inside the feature.

These always wait for the user:

| Gate | What you show | What it unlocks |
|---|---|---|
| Earlier work found | What exists, mapped to phases | Continuing from it or starting clean |
| T-shirt size | The question "What T-shirt size?" (never suggest or set one yourself) | Setting the size field |
| Design and plan | Feature: the brainstorming design, with reconciliations and open product points. Bug: the fix plan with the root cause | Implementation |
| Pre-existing review finding | The finding and the proposed fix | Touching code we did not change |
| Product question | The drafted Jira comment, with the @mention of the ticket owner visible | Posting it |
| Evidence | The evidence Artifact | Push, draft PRs, Jira evidence comment |

Silence is not approval. A deadline from someone else is not approval. Approvals from earlier sessions do not carry over. Gates that come up together can be asked in one message.

The only Jira writes are the two transitions, the size, and the two approved comments (the evidence comment includes its screenshot attachments). Never reply to other people on the ticket yourself; tell the user they asked.

## Phases

### 1. Start
0. Check for earlier work on this key: ticket status; branches, worktrees and PRs in each repo (also PRs under the parent epic's key); the evidence folder under any spelling of the key and the epic's evidence folder; simulators and emulators named after the key. If anything exists, read `references/resuming-earlier-work.md` and follow it. Step 3 waits for the user's answer; Phase 2 does not.
1. Transition the ticket to In Progress (skip if it already is).
2. Ask the user for the T-shirt size. Keep working while you wait. Find the field in the issue's editable-field metadata; if the ticket has no size field, say so. Still unanswered at the evidence gate: ask again there.
3. Read `references/workspace-and-builds.md` and `references/devices.md`, then set up one worktree per app repo and **one simulator and one emulator for this ticket**, locked before first use. Bug ticket: only the affected platform's worktree and device, sized to the ticket's environment. Never the main checkout. Never a device you did not create, even an idle one.

### 2. Read everything (feature)
Read `references/reading-and-requirements.md` first. Read in full, in parallel: the ticket, every ticket comment, the PRD, every PRD page comment, each linked Confluence page and its comments, the designs. Output: the requirements sheet (acceptance criteria with sources, reconciliations, open product points). Open product points are never yours to decide.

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
Read `references/shipping.md` first. Push and open a **draft** PR per repo; post the Jira evidence comment (HTML table plus PR links); transition to Development Complete; clean up worktrees, devices and lock.

## Common mistakes

| Thought | Reality |
|---|---|
| "I know this phase, skip its reference" | The reference holds the rules that were learned the hard way. Read it when the phase starts. |
| "I'll ask before moving the ticket" | In Progress and Development Complete are standing instructions. |
| "Suggest size M" | Ask; the user picks. |
| "A short inline plan is enough" | Feature: brainstorming skill, with all five plan sections. Bug: systematic-debugging and the fix plan. |
| "QA already attached the before shots" | Reproduce it yourself anyway, with logs unless the code proves it is purely visual. |
| "A screenshot test reproduces it, no device needed" | Reproduce on a device matched to the ticket's environment. |
| "The ticket says the other platform is fine" | Verify it. |
| "Review after QA" | Review first; QA runs on the reviewed code. |
| "They are only drafts" | Nothing is pushed or opened before evidence approval. |
| "The PRs are already open, so it is Development Complete" | Only after this session's evidence approval and the Jira comment. |
| "Keep the worktrees and devices for review fixes" | Remove the ones this session owns. A worktree is recreated in a minute. |
| "Status → In Review" | The status is Development Complete. |
| "Reasonable default for the unanswered case" | Flag it; draft the question for the ticket owner and show it to the user. |
| "KMP is merged, I'll bump the pins" | Marking ready, merging and pin updates happen only on the user's word. |
| "That simulator is idle" | Another session owns it. Create and lock your own. |
