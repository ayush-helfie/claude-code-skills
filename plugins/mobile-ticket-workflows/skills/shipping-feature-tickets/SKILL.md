---
name: shipping-feature-tickets
description: Use when the user sends a Jira ticket link or a bare key such as HD-1234 and the ticket is a new feature, story, or an extension of an existing feature in the iOS and Android apps — before reading code, planning, or touching Jira. Not for bug or QA-defect tickets.
---

# Shipping Feature Tickets

## Overview

A ticket key on its own is the instruction to ship that feature on **both iOS and Android**. Do not ask "shall I implement this?". Work the phases below in order. Each phase has a required output; the next phase does not start without it.

Fetch the issue first. If its type is Bug or a QA defect, this skill does not apply.

**Dry run:** if the user says "dry run", do every read, make no external write (Jira, GitHub, push, devices), and list each write you would have made. The current-behaviour trace is code-reading only in a dry run.

Machine setup, device, evidence and Jira mechanics: read [helfie-mobile-notes.md](helfie-mobile-notes.md) before Phase 1 step 3; it applies to every later phase. Exact accounts, paths and credentials live in the platform repos' memory, not here.

## Standing permissions and gates

The user has already approved these; do them without asking:
- Move the ticket to **In Progress** at the start.
- Move it to **Development Complete** once both draft PRs are open.
- Fix review findings that are in scope **and** caused by our change.
- Small, obviously correct fixes inside the feature.

These always wait for the user:

| Gate | What you show | What it unlocks |
|---|---|---|
| T-shirt size | The question "What T-shirt size?" (never suggest or set one yourself) | Setting the size field |
| Design and plan | The brainstorming design, with reconciliations and open product points | Implementation |
| Pre-existing review finding | The finding and the proposed fix | Touching code we did not change |
| Product question | The drafted Jira comment, with the @mention of the ticket owner visible | Posting it |
| Evidence | The evidence Artifact | Push, draft PRs, Jira evidence comment |

Silence is not approval. A deadline from someone else is not approval. Gates that come up together can be asked in one message. The only Jira writes are the two transitions, the size, and the two approved comments (the evidence comment includes its screenshot attachments); never reply to other people on the ticket yourself — tell the user they asked.

## Phases

### 1. Start
0. Check for earlier work on this key: ticket status, branches, worktrees and PRs in each repo. If any exists, tell the user what you found and ask: continue from it, or start clean. Never delete, reset or overwrite existing branches, worktrees or PRs yourself. Step 3 (setup) waits for this answer; Phase 2 reading does not.
   - In that message, map what exists to the phases (plan, code, review, QA evidence, PRs, Jira comment, status) and name the phase you would resume at: the earliest one whose required output is missing.
   - Approvals do not carry over from earlier sessions. Every gate is asked again in this session, showing the existing output (for example the existing evidence) rather than redoing it.
   - A branch already checked out in another worktree: ask whether that worktree is free to use. Never work in a worktree another session may be using, and never add a second worktree for the same branch.
1. Transition the ticket to In Progress (skip if it already is).
2. Ask the user for the T-shirt size. Keep working while you wait; set it when answered (find the field in the issue's editable-field metadata; if the ticket has no size field, say so instead of guessing one). Still unanswered at the evidence gate: ask again there.
3. Set up: one worktree per app repo from `origin/main` (add the shared KMP repo's once the trace shows it is touched) (never the main checkout), and **one simulator and one emulator for this ticket**, named after the key, with the lock written before first use (see notes). Use only those two. Never use a device you did not create, even an idle one.

### 2. Read everything
Read in full, in parallel: the ticket, every ticket comment, the PRD, every PRD page comment, each linked Confluence page and its comments, the designs.

**Output — requirements sheet:**
- Acceptance criteria, numbered, each with its source. The ticket's own ACs set the scope; when the PRD covers several stories, the other stories are context and blast radius, not work for this ticket.
- Reconciliations: where a later comment from the ticket owner or design changes the PRD body, the comment wins; list each one.
- Open product points: anything the documents do not answer. These are never yours to decide, not even as "default unless you object".

### 3. Brainstorm the plan
**REQUIRED SUB-SKILL:** invoke `superpowers:brainstorming` with the requirements sheet and follow it as written, including its hand-off to `superpowers:writing-plans`. Its approval step is the "Design and plan" gate. Design and plan documents go in the ticket's evidence folder, not into the branch. The superpowers chain ends when the plan's build tasks are done: Phases 5-9 here replace `superpowers:finishing-a-development-branch`. The current-behaviour trace below is its context-exploration step: temporary logs are the only code edits allowed before that gate. The plan must contain all of these sections:

1. **Current behaviour** (when the feature extends an existing one). Trace the flow and the API on **one** platform only; the other platform uses the same backend. Add temporary logs tagged `<KEY>-TMP`, run the app, record the real requests, responses and state changes. Every tagged log is removed before review (`grep -r "<KEY>-TMP"` returns nothing).
2. **QA test plan.** One or more cases per acceptance criterion, plus blast-radius cases: every other screen or flow that embeds or is reached from the touched code, before and after our change. Each case: id, steps, expected result, platform. Saved as a checklist file the QA agents read.
3. **Implementation**, per platform, with the work split so it can run in parallel.
4. **Accessibility ids** only on screens this ticket touches and only those the Maestro flows need.
5. **Flagged product decisions**, split into decided (by whom) and open.

Open product points: draft one concise Jira comment (what is unclear, what we need from them, by which AC), addressed to the ticket owner. Show the draft to the user. Post after approval. Build everything that does not depend on the answer meanwhile; for the unanswered case the code must only be crash-safe and otherwise behave exactly as the app does today (no new badge, text or filtering rule of your own). Still unanswered at the evidence gate: say so at the top of the Artifact and let the user decide whether to ship with it open.

### 4. Build
- Maximise parallel work: shared (KMP) code first when both apps depend on it, then iOS and Android in parallel subagents with disjoint files. Only sequence work that truly depends on earlier work.
- Stay inside the ticket's scope. Commit locally as you go; push nothing.
- A requirement you discover you missed (for example an overlooked comment) is fixed, not negotiated: correct it on both platforms, re-run review and the affected QA cases, and tell the user.

### 5. Code review (blocks QA and PRs)
Per repo touched, in parallel: an Opus subagent (`model: "opus"`) runs the `code-review` skill at **medium** on the worktree diff.

| Finding | Action |
|---|---|
| In scope and caused by our change | Fix it, no question |
| Pre-existing (code we did not change, even if our change makes it easier to hit), or outside the ticket | Ask the user first: fix here, or follow-up ticket. QA proceeds while you wait |

Re-run the affected tests after fixes.

### 6. QA run
After review fixes, per platform in parallel: a Sonnet QA agent reads the QA checklist and drives the locked device through **Maestro**, capturing a screenshot per case and a short, to-the-point screen recording per flow.

**Output — AC matrix:** one row per acceptance criterion and blast-radius case, with two proofs each:
- device: PASS/FAIL per platform, with the screenshot or recording;
- code: the file and line (or test) that makes it true.

A case passes only with a device run. "Unit tests cover it" is not a device pass; fix the flow or the feature and run again. If a state truly cannot be reached on a device, label it "not verified on device" and say why.

Open every screenshot yourself before labelling it.

### 7. Independent evidence review
Dispatch a fresh agent that has not seen the code. Give it the screenshots and recording frames and ask it to check **everything on screen**, not only the feature and the happy path: UI text, truncation, alignment, wrong language, stray states, anything odd in the surroundings. Its output is a list titled "Worth your eye".

### 8. Evidence gate
Publish one private Claude Artifact: AC matrix, screenshots and recordings grouped by case and platform, the "Worth your eye" list, open product points, and what the evidence does not prove. Send the link to the user and **wait for approval**. Report once, when both platforms are complete. Changes requested: fix, re-review the changed code, re-run the affected cases, update the same Artifact, ask again. Nothing is cleaned up before approval.

### 9. Ship (after approval only)
1. Push; open a **draft** PR per platform (and per shared repo touched), using the org PR template. Never mark ready, never request reviewers.
2. Post one Jira comment in HTML: a table of AC × iOS × Android × evidence, and the draft PR links as full URLs.
3. Transition the ticket to Development Complete.
4. Clean up: remove the worktrees, shut down **and delete** the ticket's simulator and emulator, remove the lock. Branches are pushed, so nothing is lost.

## Common mistakes

| Thought | Reality |
|---|---|
| "I'll ask before moving the ticket" | In Progress and Development Complete are standing instructions. |
| "Suggest size M" | Ask; the user picks. |
| "A short inline plan is enough" | Brainstorming skill, with all five plan sections. |
| "Review after QA" | Review first; QA runs on the reviewed code. |
| "They are only drafts" | Nothing is pushed or opened before evidence approval. |
| "Keep the worktrees and devices for review fixes" | Remove them. A worktree is recreated in a minute. |
| "Status → In Review" | The status is Development Complete. |
| "Reasonable default for the unanswered case" | Flag it; draft the question for the ticket owner. |
| "That simulator is idle" | Another session owns it. Create and lock your own. |
