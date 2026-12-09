# shipping-tickets concise pass Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Cut `shipping-tickets` by about 45% with each rule stated once, and fix three defects.

**Architecture:** SKILL.md becomes an index: Phase 1 in full, and Phases 2–10 point to their reference. Each rule lives in exactly one file. Niche troubleshooting leaves the skill.

**Tech Stack:** Markdown skill files, `claude plugin validate`.

**Spec:** `docs/superpowers/specs/2026-12-09-shipping-tickets-concise-design.md`

## Global Constraints
- No new rules, no change to the phase order or the gates.
- Plugin version `1.6.0`.
- Root: `plugins/mobile-ticket-workflows/skills/shipping-tickets/` (written as `S/` below).

## Review Focus
1. A rule removed as a "duplicate" whose only other copy is in a reference that is not loaded at that moment (Phase 1 runs before any reference is loaded). Check: every Phase 1 rule stays in SKILL.md.
2. A bug-path rule that existed only in the mistakes table. Check: each dropped row's rule appears in bug-tickets.md or devices.md.
3. Broken cross-references (a "see X" that points to removed text). Check: grep for every `references/` and "see" pointer.
4. Gate table and standing permissions still complete. Check: compare against v1.5.0 by diff.
5. Remaining contradictions about the test device and the reviewer's blindness. Check: grep "test device" and "not seen".

---

### Task 1: Dedupe the references and fix defects 1 and 3
**Files:** Modify `S/references/{bug-tickets,devices,qa-and-evidence,shipping,briefs}.md`
- [ ] bug-tickets: Phase 2's account bullet points to devices.md "Accounts". The Phase 4 test-device line follows the devices.md rule. Add the bug-only mistakes rows that are not already said (before-shots, the other platform is fine, English identical) as a short "Don't" list, only where they are not already plain.
- [ ] devices: drop "Troubleshooting" (both items). Merge capture-brief bullet 1 into Accounts.
- [ ] qa-and-evidence: drop the recording command flags. Phase 7 becomes the briefs.md template plus the frame rate. The reviewer "has not seen the code or the plan".
- [ ] shipping: §3 becomes one line pointing to the Phase 1 hop rule. Drop the `acli` sentence. Drop the Dev Complete label aside.
- [ ] briefs: the reviewer line reads "code or the plan".

### Task 2: Shrink SKILL.md and fix defect 2
**Files:** Modify `S/SKILL.md`
- [ ] Phases 2–9: one or two lines each (reference, output, gate). Phase 10 unchanged.
- [ ] Jira-writes sentence: In Progress and Dev Complete transitions (one hop at a time), the size, approved product-question comments, and one evidence comment per ticket.
- [ ] Mistakes table: keep only rationalization rows not stated plainly elsewhere in SKILL.md.

### Task 3: Ship
**Files:** `plugins/mobile-ticket-workflows/.claude-plugin/plugin.json`, `README.md`
- [ ] Version 1.6.0. Check the README row is still accurate.
- [ ] Run `claude plugin validate ./plugins/mobile-ticket-workflows`. Expected: passes.
- [ ] Run `wc -l` on the skill. Expected: about 250 lines, down from 458.
- [ ] Commit (spec, plan, skill) and `git push -u origin HEAD`.
