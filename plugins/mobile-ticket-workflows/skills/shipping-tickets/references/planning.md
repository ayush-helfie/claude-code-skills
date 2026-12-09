# Planning

Phase 3 (feature).

## The brainstorming chain
- Follow `superpowers:brainstorming` as written, including its hand-off to `superpowers:writing-plans`.
- Its design approval is the "Design and plan" gate and must include all five sections below; `writing-plans` only splits the approved implementation into tasks.
- Don't ask the user how to execute: Phase 4 fixes it (parallel subagents).
- The current-behaviour trace is the exploration step; `<KEY>-TMP` logs are the only code edits allowed before the gate.
- Design and plan docs go in `evidence/<KEY>/`, not the branch.
- The chain ends when build tasks are done; Phases 5-9 replace `superpowers:finishing-a-development-branch`.

## The five plan sections
1. **Current behaviour** (when extending a feature): trace flow and API on **one** platform (same backend), with `<KEY>-TMP` logs; record real requests, responses, state changes.
2. **QA test plan**, saved as the checklist QA agents read. Cases per AC plus blast radius (every screen or flow that embeds or is reached from touched code, before and after). Each case: id, steps, expected, platform. User-visible text: one case per app language per platform. Bulk changes (many strings/keys): a script proves every item against the source of truth; devices check a sample per screen and language.
3. **Implementation** per platform, split for parallel work.
4. **Accessibility ids**: only on touched screens, only those Maestro needs.
5. **Flagged product decisions**: decided (by whom) and open.

## Open product points
- Draft one short Jira comment: what's unclear, what we need, which AC it blocks. Address the ticket owner (the reporter unless the ticket says otherwise, or if the reporter is the user, the product person on the PRD or decision page; ask if unclear), mentioned by account id.
- Show the user with the mention visible; post only on approval. Take the mention syntax from the comment tool's description and confirm the posted mention is real.
- Build everything else meanwhile. The unanswered case must only be crash-safe and otherwise behave as the app does today: no new badge, text or filter rule.
- No "as today" to fall back on (a new feature)? Don't pick: put that choice and its options in the comment and leave that piece unbuilt.
- Re-read comments before each later gate. An answer is a new requirement: tell the user, build it on both platforms, re-run review and affected QA.
- Still open at the evidence gate: say so at the top of the Artifact; the user decides whether to ship.
