# Planning

Read at the start of Phase 3.

## The brainstorming chain

- Invoke `superpowers:brainstorming` with the requirements sheet and follow it as written, including its hand-off to `superpowers:writing-plans`.
- Its design-approval step is the "Design and plan" gate. All five sections below must be in the design the user approves there; `writing-plans` then only breaks the approved implementation into tasks.
- When `writing-plans` asks how to execute, do not put that to the user: Phase 4 already fixes it (parallel subagents).
- The current-behaviour trace is its context-exploration step. Temporary logs are the only code edits allowed before the gate.
- Design and plan documents go in `evidence/<KEY>/`, not into the branch.
- The chain ends when the plan's build tasks are done. Phases 5-9 of this skill replace `superpowers:finishing-a-development-branch`.

## The plan must contain all five sections

1. **Current behaviour** (when the feature extends an existing one). Trace the flow and the API on **one** platform only; the other platform uses the same backend. Add temporary logs tagged `<KEY>-TMP`, run the app, record the real requests, responses and state changes.
2. **QA test plan.** One or more cases per acceptance criterion, plus blast-radius cases: every other screen or flow that embeds or is reached from the touched code, before and after our change. Each case: id, steps, expected result, platform. For user-visible text, one localisation case per supported app language on each platform. Saved as a checklist file the QA agents read. For bulk changes (many strings or keys), prove every item with a script that compares the apps against the source of truth, and run device cases on a sample per screen and language instead of one case per item.
3. **Implementation**, per platform, split so the work can run in parallel.
4. **Accessibility ids** only on screens this ticket touches and only those the Maestro flows need.
5. **Flagged product decisions**, split into decided (by whom) and open.

## Open product points

- Draft one concise Jira comment: what is unclear, what we need from them, which AC it blocks. Address it to the ticket owner (the reporter unless the ticket says otherwise), mentioned by account id so they are notified. When the reporter is the user, the owner is the product person named on the PRD or the page the decision lives on; ask the user if that is not clear.
- Show the draft to the user with the mention visible. Post only after approval. Check the comment tool's description for the current mention syntax rather than guessing, and confirm the posted comment shows a real mention.
- Meanwhile build everything that does not depend on the answer. For the unanswered case the code must only be crash-safe and otherwise behave exactly as the app does today: no new badge, text or filtering rule of your own.
- Re-read the ticket's comments for the owner's answer before each later gate. An answer is a new requirement: tell the user, implement it on both platforms, re-run review and the affected QA cases.
- When the feature is new and there is no "as today" to fall back on (for example which filter an unknown value belongs under), any code picks an answer. Do not pick. Put that exact choice, with the options, in the drafted comment for the ticket owner, show it to the user, and leave that piece unbuilt until it is answered.
- Still unanswered at the evidence gate: say so at the top of the Artifact and let the user decide whether to ship with it open.
