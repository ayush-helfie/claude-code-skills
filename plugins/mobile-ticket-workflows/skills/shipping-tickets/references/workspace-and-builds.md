# Workspace and builds

Read at Phase 1 step 3, before creating a worktree or running a build. Exact paths, usernames and credentials are in the platform repos' Claude memory (`MEMORY.md` in the iOS and Android projects).

## Repos and worktrees

- Repos: `H1-App-D2C-iOS`, `H1-App-D2C-Android`, shared `helfie-kmp`. Ticket branches base on `origin/main`.
- One worktree per app repo, beside the main checkouts, named `<repo>-<key>`. Add the `helfie-kmp` worktree once the trace shows it is touched. Main checkouts stay clean on `main`.
- Design docs, plans, the QA checklist and all evidence live in an `evidence/<KEY>/` folder beside the repos, never in the branch or the worktree.
- The session may start in some other checkout or branch (for example a `production-main` worktree). Do not read code there for the ticket: create the ticket worktree from `origin/main` first and read code only in it.
- **Start the first build in the background** as soon as the worktree exists, and keep reading or planning meanwhile. A first Debug build can take more than ten minutes. Build the test target in the background too, as soon as the regression test is written, so compile errors show early.
- **Build with the flags the ticket's screens need** (repo memory lists them, for example the localisation flag behind the language picker). For a bug, keep the `origin/main` "before" build in `evidence/<KEY>/builds/before/` so a missing before shot is a reinstall, not a rebuild.

## Android

- Before the first Gradle run: `git submodule update --init --recursive`; copy `local.properties` from the main checkout; set `JAVA_HOME` to Android Studio's JBR; pass GitHub Packages credentials per command from `gh auth token` (never write or print the token).
- Never run `./gradlew --stop`; it kills daemons other worktrees share.
- Run targeted test classes; the full unit suite runs out of memory locally.

## iOS

- `mise trust . && mise install`, then `mise exec -- pod install`.
- `pod install` rewrites `project.pbxproj` and `Podfile.lock`; revert both before committing.
- Prefix `xcrun`, `xcodebuild`, `swiftlint` and `git commit` with `DEVELOPER_DIR=/Applications/Xcode.app/Contents/Developer`.
- Simulator builds that go past login must be signed (omit `CODE_SIGNING_ALLOWED=NO`, or pass `CODE_SIGN_IDENTITY=-`). A unit-test run replaces the installed app with an unsigned one; reinstall the signed build afterwards.

## Shared KMP

- Build both apps against the local KMP worktree: Android `-PhelfieKmpPath=...`; iOS a local podspec via `:umbrella:localPodspec` and a `:path` pod that is never committed.
- Never cut alpha or pre-release tags to test.

## Tests and data

- Some tests already fail on `main`; check a clean tree before blaming the change.
- Dev builds lack QA seams (scan mocks). The repo memory describes the evidence-only build switches; revert them after building and never commit them.
- Test data a fresh account lacks (history rows, special states): look for the repo's evidence-only switches or mocks first; otherwise ask the user how to seed it.
