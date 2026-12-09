# Devices

Phase 1 step 3, before creating, booting or driving any simulator or emulator.

## One simulator, one emulator, locked
- Create one simulator and one AVD per ticket, named after the key (`HD7001 iPhone`, `hd7001_emu`); give the emulator a port free in `adb devices` and other locks. If tests run while a capture agent uses the device, add a locked test device per platform (`HD7001 iPhone tests`).
- First read every lock in `~/.claude/device-locks/` (create if missing), `~/.claude/sim-locks/` and `~/.claude/emu-locks/`. Locked by another session, or not created by you: no boot, install, wipe or kill.
- Write `~/.claude/device-locks/<KEY>.md` before first use: session, date, simulator name/UDID, AVD name/serial, Maestro ports, accounts.
- Always address devices explicitly (`adb -s`, `simctl ... <udid>`, `maestro --device`); never "the booted one", `shutdown all` or `killall`.

## Host load and setup
- Before booting or capturing: if the 1-minute `sysctl -n vm.loadavg` exceeds `sysctl -n hw.ncpu`, queue device work, tell the user, do code and tests meanwhile. Boot emulators with `-no-window -no-audio`.
- After boot: apply the emulator DNS fix from repo memory; on Android set `window_animation_scale`, `transition_animation_scale`, `animator_duration_scale` to 0 (Lottie stalls Maestro).

## Driving
- A Sonnet subagent drives through Maestro; `adb`/`simctl` only for setup, screenshots, recordings. One device and one account per agent, briefed from `briefs.md`, each Maestro call with a unique `--driver-host-port`.
- Logins and language switches cost more than captures: order cases by account, then language (logout can reset the language).
- Shared Maestro env, login and language flows live where repo memory says, not in `evidence/`; if missing, have the agent save them there and record the path.
- Brief how to open the screen (entry path, popups to dismiss). Before and after shots in the same state, or explain the difference on the evidence page.

## Accounts
- Match accounts to code, not API field names: read the condition that shows the element (file:line, e.g. a button shown only when `status == INACTIVE`) and pick an account meeting exactly it, before any brief. Save condition and accounts to repo memory.
- Dev/test only: sign up a fresh random number per device via the sign-up API in repo memory (fixed OTP there), not the app screens unless sign-up is under test. Never on beta, staging or production.
- Reported on staging: reproduce on dev/test with a fresh account first; only if it doesn't show, ask the user for a staging account.
- Needs two devices on one account: your device is the one under test; fake the other with its API call. If that can't work, ask before creating and locking a second device.
