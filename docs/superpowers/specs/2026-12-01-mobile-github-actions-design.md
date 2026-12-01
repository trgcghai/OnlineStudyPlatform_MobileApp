# Mobile GitHub Actions Workflow Design

## Goal

Adapt the Android APK workflow and its companion guide to the E-Learning Learner Expo app, removing copied KinShield metadata and avoiding a build that silently targets an unrelated backend.

## Workflow

- Keep `push` on `main` and `workflow_dispatch`, with the current GitHub Release and workflow-artifact delivery model.
- Install from `package-lock.json`, run Expo prebuild for Android, and build an `arm64-v8a` release APK.
- Read the app name and version from `app.json`; use them in the APK filename and release metadata instead of copied branding or package IDs.
- Require the `EXPO_PUBLIC_API_URL` Actions repository variable and fail before building if it is missing. Do not set `EXPO_PUBLIC_WS_URL`, which the app does not consume.
- Keep keystore signing optional. If no signing secrets are configured, retain the generated preview signing behavior; if only some required secrets are present, fail clearly.
- Create a version/build-number release with the APK and SHA-256 file, upload both as a workflow artifact, and keep the existing least-required `contents: write` permission.

## Documentation

Rewrite `.github/android-apk-preview.md` in Vietnamese for this app. Explain when the workflow runs, where to configure the required API URL variable, how optional Android signing secrets work, and how to get the APK/checksum from the repository's own Releases. Avoid fixed URLs for another repository and avoid asserting an Android package ID not configured by this app.

## Validation

Review the workflow YAML and documentation for stale project names, domains, secrets, and release links. Run the mobile repository's required Expo lint and TypeScript checks; also run a workflow syntax check if an available local validator supports it.

## Scope

Only the mobile repository's Android workflow and companion guide are implementation targets. The design specification is retained separately as a planning artifact; no application source, app configuration, or dependency changes are planned.
