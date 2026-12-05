# Devices

Read at Phase 1 step 3, before creating, booting or driving any simulator or emulator, and pass its rules into every QA agent brief.

## One simulator, one emulator, locked

- One simulator and one AVD per ticket, created by this session, named after the key (for example `HD7001 iPhone`, `hd7001_emu`). Give the emulator a fixed port that `adb devices` and the other lock files show is free.
- Before creating or booting anything, read every file in `~/.claude/device-locks/` (create the folder if it is missing), and also in `~/.claude/sim-locks/` and `~/.claude/emu-locks/`, where other sessions keep locks named by device id. A device listed in another lock, or any device this session did not create, is off limits: no boot, install, wipe or kill.
- Write `~/.claude/device-locks/<KEY>.md` before first use: session, date, simulator name and UDID, AVD name and serial, Maestro ports, test accounts in use.
- Address devices explicitly every time: `adb -s <serial>`, `xcrun simctl ... <udid>`, `maestro --device <id>`. Never "the booted one", never `shutdown all` or `killall`.

## Driving

- A Sonnet subagent drives through Maestro on both platforms; `adb` and `simctl` are only for setup, screenshots and recordings. One device and one account per agent.
- Every Maestro call gets a unique `--driver-host-port`. Check `maestro hierarchy` against a screenshot of the locked device before the first tap.
- Forbid `clearState`, `clearKeychain` and uninstall in every brief; use a plain `launchApp`.

## Accounts

- On dev and test environments only, sign up a fresh random number per device (the rule and fixed OTP are in repo memory). Never on beta, staging or production.
- A ticket reported on staging: reproduce on the dev or test flavour first with a fresh account. Only if it does not show there, ask the user for a staging account; do not sign up for one.
- A bug that needs two devices on one account: this ticket's one device plays the device under test; stand in for the other with the API call it would make. If that cannot work, ask the user before creating a second device, and lock it too.

## Troubleshooting

- Emulator frozen at "QEMU2 main loop" after a crash: it is waiting on an invisible crash-report consent dialog. Kill it, move the emulator crash database aside, relaunch with `-no-audio`. Do not wipe the AVD.
- To show the user a simulator window on Xcode 27, open `DeviceHub.app` inside Xcode.
