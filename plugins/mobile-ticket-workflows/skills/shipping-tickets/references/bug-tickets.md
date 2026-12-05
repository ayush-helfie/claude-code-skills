# Bug tickets

Read at the start of Phase 2 when the ticket's type is Bug or it is a QA defect. It replaces `reading-and-requirements.md` and `planning.md`, and changes Phases 4, 6, 8 and 9 as listed below. Everything else in SKILL.md applies unchanged: In Progress, the T-shirt size question, device lock, code review, independent evidence review, the evidence gate, draft PRs, Development Complete, cleanup.

## Phase 2: Read, then reproduce

**Read in full:** the ticket, every comment, every attachment (open QA's screenshots and recordings yourself), linked tickets, and any acceptance criterion or product doc the ticket cites. If no tool you have can fetch attachment content, say so and ask the user to drop the files into `evidence/<KEY>/`; do not proceed as if you had seen them.

**Output — bug sheet:** expected result, actual result, steps, and the exact environment: platform, device model, screen size, OS version, build flavour and commit, app language, account state.

**Reproduce it yourself. Always, even when QA attached before-shots.**
- Match the ticket's environment on this ticket's locked device: same screen size and density, OS level, language, build flavour. Tickets usually give pixels only: take density, navigation mode and font scale from the named device's real spec and from QA's screenshot, and state what you assumed. A bug that depends on screen size will not show on a default device; create the simulator or AVD to the ticket's dimensions.
- Capture a "before" screenshot and a short recording of the failing path, from the code as it is on `origin/main`.
- Add temporary logs tagged `<KEY>-TMP` along the suspect path and record what actually happens: inputs, state, responses, measured sizes.
- **Skipping logs** is allowed only for a purely visual bug, and only after reading the code confirms that no logic, data or state is involved. Write that classification and the file and line it rests on into the fix plan. Measure a visual bug from the view hierarchy instead (Android `uiautomator dump`, iOS `maestro hierarchy`): the bounds of the affected views, before and after.
- Cannot reproduce: stop and tell the user what you matched and what you tried. Never fix blind.

## Phase 3: Root cause and fix plan

**REQUIRED SUB-SKILL:** invoke `superpowers:systematic-debugging`, not brainstorming. Do not propose a fix before the root cause is shown by evidence. Where the ticket's own technical notes disagree with what you observed, say so; the observation wins.

**Output — fix plan**, shown to the user. This is the "Design and plan" gate; no fix is written before approval.
1. **Root cause**, with the evidence: log lines, or file and line.
2. **Fix**: the smallest change that removes the cause. Whether logs were used or the bug was classified as visual, and why.
3. **Regression test** that fails before the fix and passes after.
4. **QA cases**: the ticket's own steps as case 1, plus blast radius: every other language, screen size, state and screen that shares the changed code. For a layout fix made for one language, the other languages are controls that must look unchanged.
5. **Other platform**: the result of the check below.
6. **Flagged product, copy or design decisions**, decided and open. Open ones follow the product-question rule in SKILL.md: draft the comment for the ticket owner, show the user, post on approval.

**Platform scope.** Fix only the platform the bug is on. Check whether the other platform has the same defect: read its code for the same cause first, and look on a device when the code cannot settle it. The ticket saying "not affected" is a claim to verify, not a result. If the other platform has it too, tell the user and ask: same ticket, or a new one.

## Phase 4: Build

- Worktree and device only for the affected platform (plus the other platform's device if the check above needs it).
- Write the regression test first and watch it fail.
- Stay on the cause. Nearby problems you notice become a proposed follow-up ticket.

## Phase 6: QA run

- Re-run the ticket's exact steps on the fixed build, on the same matched device, and capture the "after" screenshot and recording in the same state as the "before".
- Run the blast-radius cases.
- Matrix: one row per case with before, after, PASS or FAIL, and the code proof.

## Phase 8: Evidence Artifact

Same page as for features, with these changes: root cause and fix in two or three lines at the top; before and after side by side for each case; controls (other languages, sizes) shown as unchanged.

## Phase 9: Ship

- **One draft PR per bug ticket** per affected platform, even when several bugs are worked in the same session. Each ticket gets its own branch.
- Several bugs may share one evidence page; each ticket still gets its own Jira comment.
- Jira comment (HTML): PR link, root cause, fix and test, then a table of case × before × after naming the attached files, with the after shot embedded.
- Anything the ticket says must happen after the fix lands (for example capturing a visual baseline in another repo): tell the user once; do not do it.
