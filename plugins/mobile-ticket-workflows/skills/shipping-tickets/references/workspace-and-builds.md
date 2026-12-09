# Workspace and builds

Phase 1 step 3, before any worktree or build. Exact paths and credentials: `MEMORY.md` in the iOS and Android projects.

## Repos and worktrees
- `H1-App-D2C-iOS`, `H1-App-D2C-Android`, shared `helfie-kmp`; branches base on `origin/main`.
- One worktree per app repo beside the main checkouts, named `<repo>-<key>`; add `helfie-kmp` once the trace shows it's touched. Main checkouts stay clean on `main`.
- Never read ticket code in the session's starting checkout (e.g. `production-main`); create the worktree from `origin/main` first.
- Design docs, plans, QA checklist and evidence go in `evidence/<KEY>/` beside the repos, never in the branch or the worktree.
- Start the first build in the background immediately (a first Debug build can exceed ten minutes); build the test target in the background as soon as the regression test exists.
- Build with the flags the ticket's screens need (listed in repo memory, e.g. the localisation flag). Bug: keep the `origin/main` build in `evidence/<KEY>/builds/before/` so a missing before shot is a reinstall.

## Android
- Before the first Gradle run: `git submodule update --init --recursive`; copy `local.properties` from the main checkout; `JAVA_HOME` = Android Studio's JBR; GitHub Packages credentials per command from `gh auth token` (never write or print it).
- Never `./gradlew --stop` (kills shared daemons).
- Run targeted test classes; the full suite runs out of memory.

## iOS
- `mise trust . && mise install`, then `mise exec -- pod install`; revert the `project.pbxproj` and `Podfile.lock` changes it makes before committing.
- Prefix `xcrun`, `xcodebuild`, `swiftlint`, `git commit` with `DEVELOPER_DIR=/Applications/Xcode.app/Contents/Developer`.
- Builds that go past login must be signed (omit `CODE_SIGNING_ALLOWED=NO` or pass `CODE_SIGN_IDENTITY=-`). A unit-test run installs an unsigned app; reinstall the signed build after.

## Shared KMP
- Build both apps against the local KMP worktree: Android `-PhelfieKmpPath=...`; iOS a local podspec via `:umbrella:localPodspec` and an uncommitted `:path` pod.
- Never cut alpha or pre-release tags to test.

## Tests and data
- Some tests fail on `main`; check a clean tree before blaming the change.
- Dev builds lack QA seams (scan mocks): use the evidence-only switches in repo memory, revert after building, never commit.
- Data a fresh account lacks: try those switches or mocks first, else ask the user how to seed it.
