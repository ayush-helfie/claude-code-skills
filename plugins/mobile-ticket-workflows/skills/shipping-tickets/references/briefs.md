# Agent briefs

Read before dispatching any capture, QA or evidence-review agent. Fill every field; a field you cannot fill means the brief is not ready.

## Capture or QA agent

```
Device: <name, UDID or serial>, locked in ~/.claude/device-locks/<KEY>.md. Maestro --driver-host-port <port>.
  Address it explicitly every call (adb -s <serial>, simctl <udid>, maestro --device <id>); never "the booted one".
  Before the first tap, check `maestro hierarchy` against a screenshot of this device.
Build: <path to the installed build, and its commit>.
Shared flows: env <path>, login <path>, language switch <path> (from repo memory).
Forbidden: clearState, clearKeychain, uninstall; booting, wiping or killing any other device; shutdown all, killall. Use a plain launchApp.
Cases, in this order (one login per account, all languages before switching account):
  <account> (meets <code condition, file:line>):
    <language>: <case id> — open by <entry path; dismiss X>, capture <screenshot/recording> to <evidence path>
Time limit: stop and report after 10 minutes without progress on a case, with the last screenshot and hierarchy dump. Do not improvise around a blocker.
Report: per case, file paths and PASS/FAIL; anything new you had to work out (env, tap points), so it can go into the shared flows.
```

## Evidence reviewer

A fresh agent, dispatched at Phase 7.

```
You have not seen the code or the plan. Files: <screenshots, and frames extracted from each recording every 1-2 seconds>.
Check everything on screen, not only the feature and the happy path: text, truncation, alignment, language, stray states, surroundings.
Output: "Worth your eye", one line per point with the file name.
```
