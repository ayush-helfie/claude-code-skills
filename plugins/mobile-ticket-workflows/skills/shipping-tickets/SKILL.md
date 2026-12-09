---
name: shipping-tickets
description: Use when the user sends a Jira ticket link or a bare key such as HD-1234 for work in the iOS and Android apps — a new feature, story or extension of a feature, or a bug or QA defect — before reading code, reproducing, planning, or touching Jira.
---

# Shipping Tickets

A ticket key alone means "ship it"; never ask "shall I implement this?". Work the phases in order; no phase starts without the previous one's output.

Fetch the issue first. Its content picks the path, not its Jira type: a Story describing a defect (expected vs actual, repro steps, QA/UAT finding) is a bug.

| Ticket | Scope | Phases 2-3 |
|---|---|---|
| Feature, story, extension | **Both iOS and Android** | Read everything, then brainstorm the plan |
| Bug, QA defect | Affected platform; check the other | Read `references/bug-tickets.md` at Phase 2 and follow it instead (it also adjusts Phases 4, 6, 8, 9) |

Read each phase's reference when the phase starts, never earlier, never skipped. Accounts, paths and credentials are in the platform repos' memory.

**Dry run:** do every read, no external write (Jira, GitHub, push, devices); list the writes you would have made. Trace current behaviour by reading code only.

## Standing permissions and gates

Do without asking:
- **In Progress** at the start, from Open or To Do, on a ticket assigned to the user.
- **Dev Complete** (or "Development Complete"; never "In Review") at Phase 9, only after this session's evidence approval, draft PRs open and evidence comment posted. Open PRs alone don't make it Dev Complete.
- Fix review findings in scope **and** caused by our change; small, obviously correct fixes inside the feature (for a bug, only on the cause).

Always wait for the user:

| Gate | Show | Unlocks |
|---|---|---|
| Earlier work found | What exists, mapped to phases | Continue or start clean |
| Status or assignee | Status other than Open/To Do/In Progress, or not assigned to the user | Any transition or work. Never move backwards or unblock yourself |
| T-shirt size | "What T-shirt size?" — never suggest or set one; skip if already set | Setting the size |
| Design and plan | Feature: brainstorming design with reconciliations and open product points. Bug: fix plan with root cause | Implementation |
| Pre-existing review finding | Finding and proposed fix | Touching code we didn't change |
| Product question | Drafted Jira comment, @mention of the ticket owner visible | Posting it |
| Evidence | The evidence Artifact | Push, draft PRs, Jira evidence comment |

Silence, others' deadlines and earlier sessions' approvals are not approval. Gates that arise together go in one message.

Jira writes are only: the transitions above, the size, approved product-question comments, one evidence comment per ticket (with its screenshots and trimmed recordings). Never reply to others on the ticket; tell the user.

## Phases

### 1. Start
In the first message after fetching, in parallel: step 0, step 2, and Phase 2's reading. Nothing waits on anything else unless a step says so.

0. Earlier work: `git fetch origin` in each repo, then search every key spelling (`HD-1234`, `hd-1234`, `hd1234`) plus the keys of sub-tasks, linked tickets, the parent epic and any dependency the description names, across:
   - ticket status, assignee, size;
   - branches, PRs in any state, every path in `git worktree list`;
   - uncommitted/untracked files in other worktrees mentioning the key or feature terms (`git -C <wt> status --short`, then grep);
   - evidence and build folders, simulators, emulators named after the key.

   Anything found, or status not Open/To Do: follow `references/resuming-earlier-work.md`. Step 3 waits for the user's answer; Phase 2 doesn't, unless the ticket is finished or parked.
1. In Progress only from Open/To Do on the user's own ticket; otherwise the "Status or assignee" gate. Transitions go one hop at a time (Open → To Do → In Progress → Dev Complete) using hop ids in repo memory; if none, list them once and save them.
2. Size field "Tshirt Size" (`customfield_10105`, returned only when set). Set: state it. Empty: ask and keep working. Still empty at the evidence gate: ask again.
3. Read `references/workspace-and-builds.md` and `references/devices.md`; create one worktree per app repo and **one simulator and one emulator for this ticket**, locked before use. Bug: affected platform only, device created after the bug sheet to the ticket's environment. Never the main checkout; no code reading in the session's starting checkout. Start the first build in the background immediately. Never use a device you didn't create, even an idle one.

### 2. Read everything (feature)
`references/reading-and-requirements.md` → requirements sheet. If `origin/main` already meets every AC, stop and tell the user.

### 3. Brainstorm the plan (feature)
`references/planning.md`. **REQUIRED SUB-SKILL:** `superpowers:brainstorming` with the requirements sheet; the plan has the reference's five sections. Its approval is the "Design and plan" gate.

### 4. Build
- Maximise parallel work: KMP first when both apps need it, then iOS and Android in parallel subagents on disjoint files. Sequence only true dependencies.
- Stay in scope. Commit locally; push nothing.
- Before review, `grep -r "<KEY>-TMP"` returns nothing.
- A missed requirement is fixed, not negotiated: fix both platforms, re-run review and affected QA cases, tell the user.

### 5. Code review (before QA)
Per repo, in parallel: an Opus subagent (`model: "opus"`) runs `code-review` at **medium** on the worktree diff. Fix in-scope findings our change caused. Pre-existing (even if we made it easier to hit) or out-of-ticket findings: ask "fix here or follow-up ticket?"; QA proceeds meanwhile. Re-run affected tests.

### 6-8. QA, evidence review, evidence gate
`references/qa-and-evidence.md` → AC matrix (device run required), "Worth your eye" list, one private evidence Artifact. **Blocking:** a trimmed screen recording of every flow on each platform, and screenshots covering every case with no junk. Send the link once both platforms are done and **wait for approval**; nothing is pushed, opened or cleaned up before it.

### 9. Ship (after approval only)
`references/shipping.md`: draft PRs, Jira evidence comment, Dev Complete, cleanup.

### 10. Retro
At most five lines: biggest avoidable time losses, minutes, fix each. Save app-specific fixes to repo memory (accounts, flow paths, transition ids). Propose skill changes to the user; never edit the plugin cache.

## Common mistakes

| Thought | Reality |
|---|---|
| "I know this phase, skip its reference" | It holds rules learned the hard way. Read it. |
| "No branch has the key, so nothing started" | Work hides under sub-task, sibling and epic keys, and uncommitted in other worktrees. |
| "A short inline plan is enough" | Feature: brainstorming, five sections. Bug: systematic-debugging and the fix plan. |
| "Reasonable default for the unanswered case" | Flag it; draft the question for the ticket owner. |
| "They are only drafts" | Nothing is pushed or opened before evidence approval. |
| "Screenshots are enough, skip the recording" | No recording, no evidence gate. Trim it to the evidence first. |
| "KMP is merged, I'll bump the pins" | Ready, merge and pin updates only on the user's word. |
