# Changelog

## [1.2.0] - Unreleased

### Changed

- Declare the Android `namespace` in `build.gradle` and drop `package=` from the manifest, so the library builds under AGP 9 (Unity 6.3) and still builds under AGP 7.4 (Unity 2022.3).
- Read `compileSdk` and `minSdk` from Unity's Gradle properties when they exist, with literal fallbacks for Unity 2022.3.
- Remove the library `targetSdkVersion`, the pinned `buildToolsVersion` and three unused androidx dependencies.

### Removed

- Committed `.gradle`, `.idea` and `build` folders, which Unity copied into every Gradle project.

The Java class is still `com.unity.extension.UnityForegroundService`; C# callers, proguard rules and notification IDs are unchanged.
