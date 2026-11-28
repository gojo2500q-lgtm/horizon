# Unity Android build workflow

This repository is primarily a Rust project. The Unity workflow is isolated from the existing Horizon code and expects a separate Unity project under `unity/`.

## What it does

The manual GitHub Actions workflow starts a temporary `windows-latest` runner, checks out the repository, installs/uses the requested Unity editor through GameCI, builds an Android APK in batch mode, and uploads the APK as an artifact.

The runner is not a persistent Windows desktop. It cannot be reached through Tailscale and it cannot test a VR headset. It exists only for the duration of the workflow.

## Required repository secrets

Add these secrets under **Settings → Secrets and variables → Actions**:

- `UNITY_EMAIL`
- `UNITY_PASSWORD`
- `UNITY_SERIAL`

The values must belong to a Unity license that is permitted to run on a CI machine. Do not commit credentials to the repository.

## Unity project requirements

Place the Unity project in `unity/`, including:

- `unity/ProjectSettings/ProjectVersion.txt`
- `unity/Packages/manifest.json`
- an editor script exposing `BuildScript.BuildAndroid`

The workflow intentionally fails with a clear message if that project is not present. This prevents the existing Rust project from being mistaken for a Unity project.

Run it from **Actions → Unity Android build → Run workflow**. The resulting APK appears under the workflow run’s `android-apk` artifact.
