# Agent briefs

Read before dispatching a capture, QA or evidence-review agent. Agents don't read `devices.md`; the brief carries its rules. An unfillable field means the brief isn't ready.

## Capture or QA agent

```
Device: <name, UDID or serial>, locked in ~/.claude/device-locks/<KEY>.md. Maestro --driver-host-port <port>.
  Address it explicitly every call (adb -s <serial>, simctl <udid>, maestro --device <id>); never "the booted one".
  Before the first tap, check `maestro hierarchy` against a screenshot of this device.
Build: <installed build path and commit>.
Shared flows: env <path>, login <path>, language switch <path>.
Forbidden: clearState, clearKeychain, uninstall; touching any other device (boot, install, wipe, kill); shutdown all, killall. Use a plain launchApp.
Cases, in order (one login per account, all languages before switching account):
  <account> (meets <code condition, file:line>):
    <language>: <case id> — open by <entry path; dismiss X>, capture <screenshot/recording> to <evidence path>
Time limit: after 10 minutes without progress on a case, stop and report with the last screenshot and hierarchy dump. Don't improvise around blockers.
Report: per case, file paths and PASS/FAIL; anything new you worked out (env, tap points) for the shared flows.
```

## Evidence reviewer (Phase 7, fresh agent)

```
You have not seen the code or the plan. Files: <screenshots, and frames from each recording every 1-2 seconds>.
Check everything on screen, not only the feature and happy path: text, truncation, alignment, language, stray states, surroundings.
Output: "Worth your eye", one line per point with the file name.
```
