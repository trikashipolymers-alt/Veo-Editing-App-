# Implementation and verification notes

## Build fixes included

- The GitHub Actions workflow now runs `chmod +x gradlew` before invoking Gradle.
- CI installs/configures JDK 17 and the Android SDK, runs `testDebugUnitTest`, then builds both debug and release APKs.
- CI fails if the APK artifact files are missing.
- The ZIP is packaged with the Android project files directly at archive root (no enclosing `ZMExperiment/` directory).

## Verification limitation

This environment has Java but no Android SDK, and outbound access to `services.gradle.org` is unavailable. The Gradle wrapper therefore cannot download Gradle 8.9 here. No successful Kotlin compilation, unit-test run, APK build, or on-device test is claimed. GitHub Actions is configured to perform the actual build in an environment with Android tooling and dependency access.

## Features still requiring substantial implementation/integration

The `❌` items in `FEATURES.md` are not represented as completed by this package. Several require product decisions or external assets/services that are not present in the source ZIP:

- AI background/object removal, subject detection, smart reframing, auto-enhance, and AI suggestions require a selected on-device model/runtime or an online inference provider, plus model licensing, download/storage, privacy, and failure handling.
- Auto captions require a speech-recognition engine/model and language support decisions.
- A sound-effects library requires licensed sound assets (or a generated/synthesized library) and an asset browser.
- Multiple video tracks/PiP, background-video compositing, freehand masks/tracking/rotoscoping, effect/mask keyframing, speed curves/reverse/optical-flow interpolation, and true overlapping cross-dissolve require significant timeline, renderer, audio-mixing, and export-pipeline changes. They cannot be safely claimed implemented by adding UI controls alone.

The existing feature matrix remains the authoritative status report. These items are intentionally left marked `❌` rather than falsely relabelled as implemented. Existing `⚠️` items also remain unverified until built and tested on supported Android devices.
