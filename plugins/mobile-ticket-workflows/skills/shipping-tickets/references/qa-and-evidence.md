# QA and evidence

Read at the start of Phase 6. It covers Phases 6, 7 and 8. The device rules in `devices.md` apply to every QA agent.

## Phase 6: QA run

- Per platform in parallel, a Sonnet QA agent reads the QA checklist and drives the locked device through Maestro. Write its brief from the template in `briefs.md`; the evidence reviewer in Phase 7 uses the template there too.
- Screenshots: the few that prove each case, not every screen.
- Recordings: one short, to-the-point recording per flow. iOS `xcrun simctl io <udid> recordVideo --codec=h264` (stop with `kill -INT`); Android `adb -s <serial> shell screenrecord`.
- Open every screenshot yourself before labelling it.

**AC matrix:** one row per acceptance criterion and blast-radius case, with two proofs each:
- device: PASS or FAIL per platform, with the screenshot or recording;
- code: the file and line (or test) that makes it true.

A case passes only with a device run. A flaky flow is fixed and run again. If a state truly cannot be reached on a device, label it "not verified on device" and say why.

## Phase 7: independent evidence review

- Dispatch a fresh agent that has not seen the code or the plan.
- Give it the screenshots and frames extracted from the recordings (one every second or two).
- Ask it to check everything on screen, not only the feature and the happy path: UI text, truncation, alignment, wrong language, stray states, anything odd in the surroundings.
- Its output is a list titled "Worth your eye".

## Phase 8: evidence Artifact

One private Claude Artifact, in this order:
1. Open product points still unanswered, if any.
2. AC matrix.
3. Screenshots and recordings in a case × platform grid.
4. "Worth your eye".
5. Flagged product decisions, decided and open.
6. What the evidence does not prove.

- Re-encode recordings to about 540 px wide and under 15 MB each for the page; keep the raw files in `evidence/<KEY>/`.
- Send the link and wait. Ask the T-shirt size again here if it is still unanswered.
- Changes requested: fix, re-review the changed code, re-run the affected cases, update the same Artifact, ask again.
- A follow-up with no visual change (refactor, rename): tests are enough; do not re-shoot.
