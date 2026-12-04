# Contributing to AllSpark iOS

The general Contribution Guide for all ARENA projects can be found [here](https://docs.arenaxr.org/content/contributing.html).

This document covers **development rules and conventions** specific to `AllSpark-ios`. These rules are mandatory for all contributors, including automated/agentic coding tools.

## Development Rules

### 1. View Lifecycle & Persistent Settings

Use `@AppStorage` for managing persistent user preferences and UI toggles.

**Critical:** You must ensure the camera pipelines (e.g. `AVCaptureSession`) are paused/terminated correctly when navigating away from the capturing views or moving to the background. Failing to do so can result in orphaned recordings, battery drain, and memory leaks.

### 2. Privacy Filtering Patterns

Any new computer vision pipelines must respect user privacy. We utilize Vision framework to automatically identify humans in the frame.
- **Camera Frames:** Real-time facial and body blurring prefer pixelation over gaussian blur, and must be applied to video/image captures before they are transmitted.

### 3. Code Style & Architecture

- **SwiftUI First:** All new views should be written using SwiftUI rather than storyboards.
- **Background Networking:** Ensure all WebSockets gracefully handle app backgrounding and foregrounding via proper suspend events.

### 4. Dependencies — Pin All Versions

**All dependencies must use exact, pegged versions** (no `^`, `~`, or `*` ranges). This prevents version drift across environments and ensures reproducible builds for security.

**Dependency rollups.** Title a PR that updates dependencies the software ships with, such as a monthly rollup, `fix(deps): ...` (for example `fix(deps): roll up the December dependency updates`), and give its commit the same subject. release-please leaves `chore` and `build` commits out of the changelog and opens no release PR for them, so a `chore(deps):` rollup never gets released. Keep `chore(deps):` for updates that ship nothing, such as development, test or CI tooling.

All GitHub Action references in `.github/workflows/` **must** be pinned to the exact commit SHA of the official release tag, with a version comment (e.g., `uses: googleapis/release-please-action@45996ed1f6d02564a971a2fa1b5860e934307cf7 # v5.0.0`). This ensures supply-chain integrity and enables Dependabot to generate human-readable SemVer PR titles.

### 5. Magic Numbers & Constants

**No magic numbers allowed inline.** Any numerical layout properties, structural modifiers (like opacities, heights, constraints), and complex configurations (duration bounds, bitrates) must be formally extracted and organized into the `AppConstants.swift` structure. This guarantees centralized governance of our UI aesthetics and networking policies.

## Build & Test

To build the project locally, open `AllSpark-ios.xcodeproj` with Xcode.

The `AllSpark-ios` repository uses [Release Please](https://github.com/googleapis/release-please) to automate CHANGELOG generation and semantic versioning. Your PR titles *must* follow Conventional Commit standards (e.g., `feat:`, `fix:`, `chore:`). Fastlane is used to automate TestFlight deployments via `fastlane beta`.

> [!CAUTION]
> **Never use `BREAKING CHANGE` in commit/PR bodies or the `!` suffix on commit/PR types (e.g., `feat!:`, `fix!:`).** These tokens cause release-please to automatically bump the major version. Major version increments are reserved for the maintainer's explicit decision — contributors and agents do not decide what constitutes a breaking change for semver purposes.

> [!IMPORTANT]
> **Issue and PR References in Commit & PR Messages:**
> Only use `#NN` notation in commit messages, PR titles, and PR descriptions if they correspond to actual GitHub issues or pull requests. Do **not** use `#NN` notation for internal enumerations of planning docs or triage items (e.g., use `Task NN` or plain text instead), as this creates erroneous links and may result in unintended automatic actions.

> [!IMPORTANT]
> **No emoji in documentation, code comments, commit messages, or GitHub issue/PR titles and descriptions.**
> Write plain text. Emoji render inconsistently across editors, terminals, diffs, and generated release notes, and add nothing a plain word does not. This applies to all contributors, including automated/agentic coding tools. Icons in the software's own user interface are fine, but they must follow the project's existing conventions for UI icons.
