# shipping-tickets: concise pass (v1.6.0)

## Intent
Make the skill shorter without losing behaviour: each rule is stated once, in the file that is loaded when it applies, and niche one-off fixes leave the skill. Also fix the defects found in review.

## Goals / non-goals
- Goal: about 45% fewer lines. Every behaviour-changing rule survives exactly once.
- Non-goal: new rules, changes to the phase order, or changes to gates.
- Anti-goal: dropping a rule that was learned from an incident, other than the B list below.

## Approaches
- A. Dedupe only (~30–35%).
- B. A, plus moving niche troubleshooting out of the skill (~45%).
- **Picked: A+B** (user).

## Changes
**SKILL.md becomes the index.** It keeps: the overview, the path table, dry run, standing permissions, the gate table, and Phase 1 in full (it runs before any reference is loaded). Phases 2–10 shrink to one or two lines each: the reference to read, the required output, and the gate. Their detail lives in the references only.

**Each rule stated once:**
- T-shirt size: the gate table plus Phase 1 step 2. Remove it from the mistakes table; qa-and-evidence keeps the one-line "ask again at the gate".
- Dev Complete condition: standing permissions only. shipping.md §3 keeps only how to transition.
- One-hop transitions and saved ids: Phase 1 step 1 only. shipping.md points to it.
- Accounts matched to the code condition: devices.md "Accounts" only. bug-tickets.md and the capture-brief bullet point to it.
- Evidence reviewer: briefs.md holds the template. qa-and-evidence Phase 7 is reduced to "dispatch with the briefs.md template, with frames every 1–2 s".
- The "Sonnet subagent drives Maestro" line: devices.md only.

**Common mistakes table:** cut to rows that catch a real rationalization that is not plainly stated nearby. The bug-only rows move into bug-tickets.md, where a row does not repeat its rule.

**B: removed from the skill and handed to the user for repo memory:**
- devices.md Troubleshooting: the QEMU crash-consent freeze, and DeviceHub on Xcode 27.
- shipping.md: the `acli` note.
- qa-and-evidence.md: the recording command flags (`--codec=h264`, `kill -INT`, `screenrecord`).

## Defect fixes
1. Test device: bug-tickets Phase 4 follows the devices.md rule (a separate test device only when tests run alongside capture).
2. Jira writes: "transitions to In Progress and Dev Complete, the size, the product-question comments and the evidence comment (one per ticket), all approved as above".
3. Evidence reviewer: "has not seen the code or the plan" in both places.

## Ship
Bump to 1.6.0, run `claude plugin validate`, update the README row if needed (marketplace description unchanged), commit, and push this branch.
