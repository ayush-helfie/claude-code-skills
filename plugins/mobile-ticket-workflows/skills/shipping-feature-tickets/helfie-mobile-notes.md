# Helfie mobile notes

Working notes for `shipping-feature-tickets`. Exact phone numbers, OTPs, usernames, absolute paths and device ids are deliberately absent: read them from the platform repo's Claude memory (`MEMORY.md` in the iOS and Android projects) or ask the user.

## Repos and worktrees

- Repos: `H1-App-D2C-iOS`, `H1-App-D2C-Android`, shared `helfie-kmp`. Ticket branches base on `origin/main`.
- Worktrees sit beside the main checkouts, named `<repo>-<key>`. Main checkouts stay clean on `main`.
- Android worktree before the first Gradle run: `git submodule update --init --recursive`, copy `local.properties` from the main checkout, set `JAVA_HOME` to Android Studio's JBR, pass GitHub Packages credentials per command from `gh auth token` (never write or print the token).
- iOS worktree: `mise trust . && mise install`, then `mise exec -- pod install`. `pod install` rewrites `project.pbxproj` and `Podfile.lock`; revert both before committing. Prefix `xcrun`, `xcodebuild`, `swiftlint` and `git commit` with `DEVELOPER_DIR=/Applications/Xcode.app/Contents/Developer`.
- A change spanning `helfie-kmp`: build both apps against the local KMP worktree (Android `-PhelfieKmpPath=...`; iOS local podspec via `:umbrella:localPodspec` and a `:path` pod that is never committed). Never cut alpha or pre-release tags to test.
- Never run `./gradlew --stop`; it kills daemons other worktrees share. Run targeted test classes; the full Android unit suite runs out of memory locally. Some tests already fail on `main`; check a clean tree before blaming the change.
- Test data a fresh account lacks (history rows, special states): look for the repo's evidence-only switches or mocks first; otherwise ask the user how to seed it. Label anything unreachable "not verified on device".
- Dev builds lack QA seams (scan mocks). The repo memory describes the evidence-only build switches; revert them after building and never commit them.

## Devices

- One simulator and one AVD per ticket, created by this session, named after the key (for example `HD7001 iPhone`, `hd7001_emu`). Give the emulator a fixed port.
- Lock: write `~/.claude/device-locks/<KEY>.md` (create the folder if it is missing) with the session, date, simulator name and UDID, AVD name and serial, Maestro ports, and the test accounts in use. Before creating or booting anything, read every file in that folder; a device listed in another lock, or any device this session did not create, is off limits (no boot, install, wipe, kill).
- Always address devices explicitly: `adb -s <serial>`, `xcrun simctl ... <udid>`, `maestro --device <id>`. Never "the booted one", never `shutdown all` or `killall`.
- Device driving is done by a Sonnet subagent using Maestro on both platforms; `adb`/`simctl` only for setup, screenshots and recordings. One device and one account per agent.
- Every Maestro call gets a unique `--driver-host-port`; check `maestro hierarchy` against a screenshot of the locked device before the first tap. Forbid `clearState`, `clearKeychain` and uninstall in every brief; use a plain `launchApp`.
- Accounts: on dev and test environments only, sign up a fresh random number per device (rule and fixed OTP are in repo memory). Never on beta, staging or production.
- iOS simulator builds that go past login must be signed (omit `CODE_SIGNING_ALLOWED=NO`, or pass `CODE_SIGN_IDENTITY=-`). A unit-test run replaces the installed app with an unsigned one; reinstall the signed build afterwards.
- Emulator appears frozen at "QEMU2 main loop" after a crash: it is waiting on an invisible crash-report consent dialog. Kill it, move the emulator crash database aside, relaunch with `-no-audio`. Do not wipe the AVD.
- To show the user a simulator window on Xcode 27, open `DeviceHub.app` inside Xcode.

## Evidence

- Screenshots: the few that prove each case, not every screen. Features with user-visible text: one localisation case per supported app language on each platform, not every case in every language.
- Recordings: iOS `xcrun simctl io <udid> recordVideo --codec=h264` (stop with `kill -INT`); Android `adb -s <serial> shell screenrecord`. Re-encode to about 540 px wide and under 15 MB each for the page; keep the raw files locally.
- For the independent reviewer, extract frames from recordings (one every second or two) so it can read them.
- Artifact page layout: AC matrix at the top; then case × platform grid; "Worth your eye"; flagged product decisions (decided / open); what is not proven. Private; the user decides on sharing.
- No visual change in a follow-up (refactor, rename)? Tests are enough; do not re-shoot.
- The QA checklist and all evidence files live in an `evidence/<KEY>/` folder beside the repos, outside the worktrees, so cleanup does not delete them.

## Jira

- Confluence page comments are not returned with the page. Search for them (`type = comment AND container = <pageId>`), then read each long one in full; a zero result is worth stating in the requirements sheet.
- Transitions go one hop at a time: Open → To Do → In Progress → Development Complete.
- Evidence comment: `addOrEditJiraIssueComment` with `contentFormat: "html"`. Attach files with the connector's `uploadAttachmentToJiraIssue` (run the returned upload command, then call again with the `fileId`). Embed an attached file with a `media-single` figure carrying the `fileId`; do not also pass `inlineFileId`. Pass `commentId` to edit your own comment instead of adding a second.
- The Artifact is private, so the Jira table's evidence column points at screenshots attached to the ticket (one per case that proves it), not at the Artifact.
- `acli` can list and delete attachments (for duplicates); it cannot upload.
- Mention markup in an HTML comment: check the connector's comment tool description for the current mention syntax rather than guessing, and confirm the posted comment shows a real mention.
- Product-question comment: mention the ticket owner (the reporter unless the ticket says otherwise) by account id so they are notified; the draft shown to the user must display the mention.

## Pull requests

- One draft PR per ticket per platform. Work that belongs to another ticket goes to its own branch.
- Body: exactly the org template from `Helfie-Platform/.github` (`pull_request_template.md`): Ticket link, User-Facing Changes, Technical Changes, Feature Flags, Risks; "None" for empty sections. Fetch it with `gh api` before `gh pr create --draft --body`.
- When reporting PRs to the user, print full plain URLs, never `[#123](...)`.
- Review findings outside the ticket: recommend a follow-up ticket; they enter this PR only when the user says "fix here".
