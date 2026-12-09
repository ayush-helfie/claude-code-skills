# Bug tickets

Phase 2, when the ticket describes a defect, whatever its type. Replaces `reading-and-requirements.md` and `planning.md` and adjusts Phases 4, 6, 8, 9 below; the rest of SKILL.md applies. Beats any conflicting repo memory note.

## Phase 2: Read, then reproduce
**Read in full:** ticket, comments, attachments (open QA's screenshots and recordings yourself), linked tickets, any cited AC or product doc. Can't fetch attachments? Say so, ask for them in `evidence/<KEY>/`, and don't act as if seen.

**Bug sheet:** expected, actual, steps, exact environment (platform, device model, screen size, OS, build flavour and commit, language, account state).

**Reproduce it yourself, always**, even when QA attached before shots:
- Match the environment on the locked device: screen size and density, OS, language, flavour. Tickets give pixels only: take density, navigation mode and font scale from the named device's spec and QA's screenshot; state assumptions. Size-dependent bugs need a simulator/AVD built to the ticket's dimensions. A screenshot or unit test doesn't replace this.
- Pick the account by the code condition (`devices.md` "Accounts") before briefing from `briefs.md`.
- Capture before screenshot and recording from `origin/main`, every variant QA will need (all languages for a localisation bug) in this first pass.
- **Write the regression test in parallel** once the code read names a suspect. Failing on `origin/main` for that reason proves the root cause: show the fix plan marked "device repro still running". If the device disagrees later, the device wins.
- Add `<KEY>-TMP` logs on the suspect path; record inputs, state, responses, measured sizes.
- **Skip logs** only for a purely visual bug, after the code confirms no logic, data or state is involved; put that and its file:line in the fix plan. Measure from the view hierarchy instead (Android `uiautomator dump`, iOS `maestro hierarchy`), bounds before and after.
- Intermittent: try at least ten times, then force the race (throttled/offline network, `<KEY>-TMP` delay, backgrounding) before calling it unreproducible.
- Can't reproduce: stop, report what you matched and tried; never fix blind. Already fixed on `origin/main`: name the commit and PR, stop.
- Dry run: root cause from the code read, labelled a hypothesis with the fix plan.

## Phase 3: Root cause and fix plan
**REQUIRED SUB-SKILL:** `superpowers:systematic-debugging`, not brainstorming. No fix before evidence shows the cause; where the ticket's technical notes disagree, observation wins.

**Fix plan** = the "Design and plan" gate:
1. **Root cause** with evidence (log lines or file:line).
2. **Fix**: smallest change removing the cause; logs used or visual classification, and why.
3. **Regression test**: fails before, passes after.
4. **QA cases**: ticket steps as case 1, plus every language, screen size, state and screen sharing the changed code. For a one-language layout fix, other languages are controls that must look unchanged.
5. **Controls identical: how.** Visual fix: before any device run, prove controls (usually English) render as before via side-by-side render or snapshot of old vs new. A reused shared style is a claim, not proof: font, weight, icon, offsets must match. Caught here, it's settled at the gate; caught on device, it costs a re-capture.
6. **Other platform**: the check's result.
7. **Product, copy or design decisions**, decided and open. Open ones: draft one Jira comment to the ticket owner (the reporter unless the ticket says otherwise; if that is the user, the product person on the decision page), mentioned by account id; show the user, post only on approval. Until answered, the code only stays crash-safe and behaves as today.

**Platform scope:** fix only the affected platform. Check the other for the same cause in code, on a device if code can't settle it; "not affected" in the ticket is a claim. Also affected: ask the user, same ticket or new.

**Bigger than one platform:** needs both apps, KMP or a product decision? Say so and use feature scope (both platforms, KMP first, PR order per `shipping.md`). Backend cause: name it with evidence, tell the user, fix only the app side; never touch backend repos.

## Phase 4: Build
- Worktree and device for the affected platform only (plus the other's device if the check needs it).
- Regression test first, watch it fail. While a capture agent uses the device, run tests on the test device (`devices.md`).
- Stay on the cause; nearby problems become a proposed follow-up ticket.

## Phase 6: QA run
- Re-run the ticket's steps on the fixed build, same device, capturing after shots and recording in the same state as before. Recording and screenshot rules from `qa-and-evidence.md` apply to before and after.
- Run the blast-radius cases. Matrix: per case, before, after, PASS/FAIL, code proof.

## Phase 8: Evidence Artifact
As for features, plus: root cause and fix in two or three lines on top; before/after side by side per case; controls shown unchanged.

## Phase 9: Ship
- **One draft PR and branch per bug ticket** per affected platform, even when bugs share a session.
- Bugs may share an evidence page; each ticket gets its own Jira comment: PR link, root cause, fix and test, then a case × before × after table naming the attached screenshots and trimmed recordings, after shot embedded.
- Post-fix follow-ups the ticket names (e.g. a visual baseline in another repo): tell the user once; don't do them.
