# Mobile GitHub Actions Release Workflow Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Adapt the mobile repository's Android APK release workflow and guide for E-Learning Learner.

**Architecture:** Keep the existing GitHub Actions/Gradle release flow and change only its workflow and companion Markdown guide. Read the app's display name/version from `app.json`, require the API URL through repository configuration, and preserve optional APK signing with explicit validation.

**Tech Stack:** GitHub Actions, Expo SDK 58 prebuild, Node.js 22/npm, Gradle, GitHub CLI, Markdown.

---

### Task 1: Update Android APK release workflow

**Files:**
- Modify: `.github/workflows/android-apk-preview.yml`

- [ ] **Step 1: Check the Expo prebuild command against the matching docs**

Read `https://docs.expo.dev/versions/v58.0.0/` and `https://docs.expo.dev/llms.txt`, then check the installed SDK 58 CLI with `npx expo prebuild --help`. Use `npx expo prebuild --platform android --no-install`: `--clean` and `--non-interactive` are not supported options, prebuild cleans generated native files by default, and dependencies have already been installed with `npm ci`. Keep project dependencies and app source unchanged.

- [ ] **Step 2: Remove copied project metadata and require the API URL**

Keep the `main` push and manual triggers, Node 22, `npm ci`, JDK 21, Gradle cache, Android prebuild, arm64-v8a Gradle build, Release creation, and artifact upload. Rename the workflow/job for E-Learning Learner. Set only `EXPO_PUBLIC_API_URL: ${{ vars.EXPO_PUBLIC_API_URL }}` at job scope and add an early shell check that prints a GitHub Actions `::error::` and exits nonzero when it is empty. Do not retain the KinShield URL or set `EXPO_PUBLIC_WS_URL`.

- [ ] **Step 3: Build release metadata from the mobile app**

Read `expo.name` and `expo.version` from `app.json` in the metadata step. Use a sanitized lowercase name for the APK filename and derive the versioned tag as `v<version>-build.<run_number>`, appending the run attempt for reruns. Keep the SHA-256 sidecar. Use the app name in release title/notes and summary; remove the copied `click.kinshield.mobile` package ID and external repository links.

- [ ] **Step 4: Validate optional signing secrets**

Treat all four `ANDROID_KEYSTORE_BASE64`, `ANDROID_KEYSTORE_PASSWORD`, `ANDROID_KEY_ALIAS`, and `ANDROID_KEY_PASSWORD` secrets being empty as the preview-signing case. If any but not all are configured, fail with a clear `::error::`; if all are configured, decode the keystore, align/sign/verify the APK as before, and remove temporary keystore files. Keep the existing `contents: write` permission required to create Releases.

- [ ] **Step 5: Review workflow and run available checks**

Run `git diff --check`. If `actionlint` is installed, run `actionlint .github/workflows/android-apk-preview.yml`; otherwise report that no local actionlint check was available. From the mobile repo, run `npm run lint` and `npm run typecheck`; both must pass.

### Task 2: Rewrite the Android APK guide

**Files:**
- Modify: `.github/android-apk-preview.md`

- [ ] **Step 1: Document the repository-specific release flow**

Write in Vietnamese. Explain that pushes to `main` and manual runs on `main` build an arm64-v8a APK, create a version/build-number GitHub Release with APK and SHA-256 assets, and upload a workflow artifact. Tell readers to use this repository's Releases page rather than hard-coding a different repository URL.

- [ ] **Step 2: Document the required API variable and optional signing**

Give the GitHub settings path for adding `EXPO_PUBLIC_API_URL` as an Actions repository variable and state that a non-empty production/reachable API base URL must be configured before a release. Document the four optional signing secrets, their all-or-none requirement, and the warning that preview signing does not preserve the signing identity needed for in-place upgrades. Use app-appropriate keystore naming and include a Windows-compatible base64 command alongside the keytool command.

- [ ] **Step 3: Scan the changed files for copied values**

Search both changed files for `KinShield`, `kinshield`, `api-core.kinshield.click`, `MoMo-Techday`, `d4cclothing`, and stale hard-coded repository release URLs. Confirm no copied brand, backend, package ID, or repository URL remains; run `git diff --check`.
