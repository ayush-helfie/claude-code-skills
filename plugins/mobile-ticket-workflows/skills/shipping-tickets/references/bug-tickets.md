# Bug tickets

Read at the start of Phase 2 when the ticket describes a defect, whatever its Jira type. It replaces `reading-and-requirements.md` and `planning.md`, and changes Phases 4, 6, 8 and 9 as listed below. Everything else in SKILL.md applies unchanged: In Progress, the T-shirt size question, device lock, code review, independent evidence review, the evidence gate, draft PRs, Dev Complete, cleanup. Where a repo memory note disagrees with this file (for example about when to capture before-shots), this file wins.

## Phase 2: Read, then reproduce

**Read in full:** the ticket, every comment, every attachment (open QA's screenshots and recordings yourself), linked tickets, and any acceptance criterion or product doc the ticket cites. If no tool you have can fetch attachment content, say so and ask the user to drop the files into `evidence/<KEY>/`; do not proceed as if you had seen them.

**Output — bug sheet:** expected result, actual result, steps, and the exact environment: platform, device model, screen size, OS version, build flavour and commit, app language, account state.

**Reproduce it yourself. Always, even when QA attached before-shots.**
- Match the ticket's environment on this ticket's locked device: same screen size and density, OS level, language, build flavour. Tickets usually give pixels only: take density, navigation mode and font scale from the named device's real spec and from QA's screenshot, and state what you assumed. A bug that depends on screen size will not show on a default device; create the simulator or AVD to the ticket's dimensions.
- Pick the account by the code's condition, not by what an API field seems to say: read the code that decides whether the affected element shows (for example a cell that shows a button only when `status == INACTIVE`), then check candidate accounts against that exact condition. Do this before briefing a capture agent, and brief it from `briefs.md`.
- Capture a "before" screenshot and a short recording of the failing path, from the code as it is on `origin/main`. Capture every variant the QA cases will need (all app languages for a localisation ticket) in this first pass.
- **Write the regression test in parallel with the device repro**, as soon as the code read names a suspect. A test that fails on `origin/main` for that reason proves the root cause: show the fix plan then, marked "device repro still running". If the device later disagrees, the device wins.
- Add temporary logs tagged `<KEY>-TMP` along the suspect path and record what actually happens: inputs, state, responses, measured sizes.
- **Skipping logs** is allowed only for a purely visual bug, and only after reading the code confirms that no logic, data or state is involved. Write that classification and the file and line it rests on into the fix plan. Measure a visual bug from the view hierarchy instead (Android `uiautomator dump`, iOS `maestro hierarchy`): the bounds of the affected views, before and after.
- Intermittent bug: try at least ten times, then force the suspected race (throttled or offline network, a `<KEY>-TMP` delay at the suspect point, backgrounding at the critical moment) before calling it not reproducible.
- Cannot reproduce: stop and tell the user what you matched and what you tried. Never fix blind. If it does not reproduce because the fix is already on `origin/main`, say which commit and PR, and stop.
- Dry run: you cannot reproduce. Give the root cause from the code read and label it and the fix plan a hypothesis, to be confirmed by reproduction.

## Phase 3: Root cause and fix plan

**REQUIRED SUB-SKILL:** invoke `superpowers:systematic-debugging`, not brainstorming. Do not propose a fix before the root cause is shown by evidence. Where the ticket's own technical notes disagree with what you observed, say so; the observation wins.

**Output — fix plan**, shown to the user. This is the "Design and plan" gate; no fix is written before approval.
1. **Root cause**, with the evidence: log lines, or file and line.
2. **Fix**: the smallest change that removes the cause. Whether logs were used or the bug was classified as visual, and why.
3. **Regression test** that fails before the fix and passes after.
4. **QA cases**: the ticket's own steps as case 1, plus blast radius: every other language, screen size, state and screen that shares the changed code. For a layout fix made for one language, the other languages are controls that must look unchanged.
5. **Controls stay identical: how.** For a visual fix, say how you checked that the controls (usually English) render exactly as before, and check it **before any device run**: a side-by-side render or a snapshot test of the old asset or view against the new one. Reusing an existing shared style or component is a claim to check, not a proof: font, weight, icon and offsets must all match the old image. A difference found here is settled at the gate; found on the device, it costs a second capture run.
6. **Other platform**: the result of the check below.
7. **Flagged product, copy or design decisions**, decided and open. Open ones follow the product-question rule in SKILL.md: draft the comment for the ticket owner, show the user, post on approval.

**Platform scope.** Fix only the platform the bug is on. Check whether the other platform has the same defect: read its code for the same cause first, and look on a device when the code cannot settle it. The ticket saying "not affected" is a claim to verify, not a result. If the other platform has it too, tell the user and ask: same ticket, or a new one.

**When a bug is bigger than one platform.** If the fix needs both apps, shared KMP code or a product decision, say so in the fix plan and use the feature rules for scope: both platforms, KMP first, PR order as in `shipping.md`. If part of the cause is in the backend, name it and the evidence, tell the user, and fix only the app side; never touch a backend repo.

## Phase 4: Build

- Worktree and device only for the affected platform (plus the other platform's device if the check above needs it).
- Write the regression test first and watch it fail. Run tests on this ticket's separate test device (see `devices.md`), not the capture device.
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
