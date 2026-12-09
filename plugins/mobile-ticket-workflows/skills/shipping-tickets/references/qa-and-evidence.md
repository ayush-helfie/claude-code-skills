# QA and evidence

Phases 6-8. QA starts after review fixes. Brief every agent from `briefs.md`.

## Phase 6: QA run
- Per platform in parallel, a Sonnet agent runs the QA checklist on the locked device through Maestro.
- **Recordings are blocking:** every flow has a screen recording on each platform. A flow without one is not done, and the evidence gate cannot be reached without it.
- **Screenshots:** every case has the shot(s) that show its expected result, and nothing else: no duplicates, transitions, loading frames or unrelated screens. Open every screenshot yourself before labelling it.
- **Trim before use:** cut each recording to the part that shows the evidence (e.g. `ffmpeg -ss <start> -to <end>`), dropping setup, login and idle time. Only trimmed recordings go on the Artifact or Jira; raw files stay in `evidence/<KEY>/`.
- **AC matrix**: one row per AC and blast-radius case, with a device proof (PASS/FAIL per platform, screenshot and recording) and a code proof (file:line or test).
- Only a device run passes a case; "unit tests cover it" doesn't. Fix and re-run flaky flows. A truly unreachable state is labelled "not verified on device", with why.

## Phase 7: evidence review
Dispatch the evidence reviewer from `briefs.md`; it returns "Worth your eye".

## Phase 8: evidence Artifact
One private Claude Artifact, in order: unanswered product points; AC matrix; screenshots and recordings in a case × platform grid; "Worth your eye"; product decisions, decided and open; what the evidence doesn't prove.
- Trimmed recordings re-encoded to ~540 px wide and under 15 MB.
- Send the link and wait. Ask the T-shirt size again if still unset.
- Changes requested: fix, re-review the changed code, re-run affected cases, update the same Artifact, ask again. No visual change (refactor, rename): tests suffice, no re-shoot.
