# Devices

Read at Phase 1 step 3, before creating, booting or driving any simulator or emulator.

## One simulator, one emulator, locked

- One simulator and one AVD per ticket, created by this session, named after the key (for example `HD7001 iPhone`, `hd7001_emu`). Give the emulator a fixed port that `adb devices` and the other lock files show is free. When unit or snapshot tests run while capture agents use the device, add one test device per platform (`HD7001 iPhone tests`), created and locked the same way, so tests never replace the app a capture agent is driving.
- Before creating or booting anything, read every file in `~/.claude/device-locks/` (create the folder if it is missing), and also in `~/.claude/sim-locks/` and `~/.claude/emu-locks/`, where other sessions keep locks named by device id. A device listed in another lock, or any device this session did not create, is off limits: no boot, install, wipe or kill.
- Write `~/.claude/device-locks/<KEY>.md` before first use: session, date, simulator name and UDID, AVD name and serial, Maestro ports, test accounts in use.
- Address devices explicitly every time: `adb -s <serial>`, `xcrun simctl ... <udid>`, `maestro --device <id>`. Never "the booted one", never `shutdown all` or `killall`.

## Host load and setup

- Before booting or a capture run, compare `sysctl -n vm.loadavg` (1-minute) with `sysctl -n hw.ncpu`. Above the core count, queue the device work, tell the user, and do code and test work meanwhile. Boot emulators headless (`-no-window -no-audio`).
- Right after boot: apply the emulator DNS fix from repo memory, and on Android set `window_animation_scale`, `transition_animation_scale` and `animator_duration_scale` to 0, so endless animations (Lottie) do not stall Maestro.

## Driving

- A Sonnet subagent drives through Maestro on both platforms; `adb` and `simctl` are only for setup, screenshots and recordings. One device and one account per agent, briefed from `briefs.md`.
- Every Maestro call gets a unique `--driver-host-port`. Check `maestro hierarchy` against a screenshot of the locked device before the first tap.

Logins and language switches cost more than the captures. When filling a brief:
- **Order cases by account, then language,** so each account logs in once. Logging out can reset the app language, so finish every language on one account before switching.
- **Point at reusable flows.** The Maestro environment script and the login and language-switch flows live in a shared place named in repo memory, not in a ticket's `evidence/` folder. If they do not exist yet, have the agent save what it builds there and add the path to repo memory.
- **Say how to open the screen,** not only which screen: the entry path, and what to dismiss on the way (auto-popup sheets, banners). Before and after shots must be taken in the same state, or the difference has to be explained on the evidence page.

## Accounts

- Match accounts to the code, not to API field names. Before any brief, read the condition that shows the element under test (the view or cell that decides it, with file and line; for example a button shown only when `status == INACTIVE`), then pick or create an account that meets exactly that condition. A brief with the wrong account is a wasted run. Note the condition and the matching accounts in repo memory.
- On dev and test environments only, sign up a fresh random number per device (the rule and fixed OTP are in repo memory), with the sign-up API in repo memory rather than the app's screens unless sign-up is under test. Never on beta, staging or production.
- A ticket reported on staging: reproduce on the dev or test flavour first with a fresh account. Only if it does not show there, ask the user for a staging account; do not sign up for one.
- A bug that needs two devices on one account: this ticket's one device plays the device under test; stand in for the other with the API call it would make. If that cannot work, ask the user before creating a second device, and lock it too.
