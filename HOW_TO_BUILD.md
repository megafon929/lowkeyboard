# How to build LowKeyboard

## Requirements

JDK 17+ and the Android SDK (compileSdk 34).

## Release build

```
./gradlew assembleRelease
```

The APK is written to `app/build/outputs/apk/release/`.

- `minSdk 15`, `targetSdk 25`, Java 8 source level, no dependencies.
- The release build uses R8 (`minifyEnabled`, `shrinkResources`) and keeps only `en` and `ru`
  string resources (`resConfigs`).
- **Release builds are signed** with the **debug key** (`signingConfig signingConfigs.debug` in
  `app/build.gradle`) so that the APK can be installed right away. Replace `signingConfig` with your
  own key before distributing it.
- Lint for `ExpiredTargetSdkVersion` is disabled because `targetSdk 25` is intentional.

## Building into the system image (preinstalled app)

- Put the APK into `/system/app/LowKeyboard/LowKeyboard.apk` (permissions `644`).
- The keyboard declares an `en_US` keyboard subtype so the system treats it as a regular IME;
  by default it offers English plus the current system language.
- To make it the default keyboard, set it in your ROM's default input method configuration.

> The behaviour on a specific firmware (automatic enabling, default selection) depends on the
> Android version and ROM and should be checked on the target device.

## Project layout

```
app/src/main/java/com/m929/lowkeyboard/
  KbService.java       input method service (InputConnection, editor actions, auto caps)
  KbView.java          the keyboard: layout, drawing, touch handling, popups
  Layouts.java         all layouts and long-press characters (generated, see tools/)
  Theme.java           colour schemes and dimensions
  GlobeIcon.java       globe icon as Path commands (generated from an SVG, see tools/)
  SettingsActivity.java  settings screen
tools/
  gen_layouts.py       generates Layouts.java
  svg2java.py          converts the globe SVG path to GlobeIcon.java
```

`Layouts.java` and `GlobeIcon.java` are generated: regenerate them with the scripts in `tools/`
instead of editing them by hand. How to add a language or a theme is described in the README.
