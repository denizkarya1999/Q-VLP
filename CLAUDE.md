# CLAUDE.md

Guidance for Claude Code when working in this repository. The README is the full reference
for what the app does and what has been verified on a phone. This file covers what you need
to build, test and change the code safely.

## What this is

Q-VLP is an Android research app (Kotlin, Camera2) for visible-light positioning. Data
Collection Mode records frames of ceiling LEDs at numbered positions and builds the
fingerprint file `final.csv`. Inference Mode runs two TorchScript models on the camera
preview with PyTorch Android: one finds each LED, the other names it from its on-off keying
code. The app is derived from RoTemplate; `app` is the only module.

- Application ID and namespace: `com.developer27.qvlp`
- SDK levels: min 26, target 34, compile 34
- Build: Gradle 8.9 (wrapper), Android Gradle Plugin 8.7.1, Kotlin 1.9.22

## Commands

```bash
./gradlew :app:assembleDebug             # debug APK
./gradlew :app:testDebugUnitTest         # unit tests, run on the computer
./gradlew :app:connectedDebugAndroidTest # instrumented tests, need a connected phone
```

- Use JDK 17 or 21. JDK 25 cannot run this project's Gradle 8.9 build.
- The Android SDK location comes from `local.properties`, which is not committed.
- Run one unit test class with
  `./gradlew :app:testDebugUnitTest --tests "com.developer27.qvlp.vision.LedDetectorTest"`.

## Where things are

Under `app/src/main/java/com/developer27/qvlp/`:

- `camera/`: choosing and fixing the camera and lens, the research preset and capture policy,
  focus and white balance, recovery.
- `capture/`: a capture and its session: frames, the session layout on disk, `final.csv`,
  public storage, post-inference files.
- `inference/`: the two models, LED boxes and tracks, the preview overlay, live centroids.
- `vision/`: LED detection, blob centroids and PNG encoding, written in Kotlin with no CV library.
- `app/src/main/assets/`: the two shipped models.
- `hardware/LEDs/`: the Arduino sketch of each of the four LED transmitters.
- `screenshots/`: the numbered pictures the README shows.

Most classes in `camera/`, `capture/`, `inference/` and `vision/` have a unit test of the same
name under `app/src/test/`. Add or update that test with every change in logic.

## Things to know before changing code

- **Capture checks are deliberate.** Capture is refused when a setting or a measurement cannot
  be confirmed. Never substitute another lens silently, never loosen a timing tolerance, and
  never use a phone-model name to skip validation. Saved timestamps and frame durations are
  written as the camera reported them.
- **No emulator.** PyTorch Android 2.1.0 is the only native library and is packaged for
  `arm64-v8a` only. Anything that runs a model can only be tried on a phone.
- **Say only what was checked.** The README records what was tried on a Pixel 8a and what was
  not ("Remaining requirements"). A successful build or a passing unit test is not a device
  check. Do not write that something works on the phone unless it was run there, and keep that
  section up to date when the code changes.
- **Release signing.** The release build type is signed with the project's development
  certificate on purpose, so it can update the installed research app without deleting its
  sessions. Do not change the signing setup without being asked.
- **`artifacts/` is ignored.** Built APKs and verification output go there and are not committed.
- **LED codes.** The four codes in `hardware/LEDs/` must stay different under any shift,
  because a code repeated without a pause has no beginning. The README's "LED transmitters"
  section explains why. The shipped models were trained on frames of the present codes.

## Commit messages

Commit subjects in this repository follow one form, with the author's initials and the date:

```
<DKA - November 19th 2026> {Find blob centroids on the live preview as CV Processing, version 1.4.0}
```

Inside the braces is a plain imperative sentence, with the version when the commit sets one.

## Releasing a version

Keep these in step: `versionCode` and `versionName` in `app/build.gradle.kts`, the version and
release date at the top of `README.md`, and `project_release_date` in
`app/src/main/res/values/strings.xml`. Retake the numbered screenshots that the change affects.
