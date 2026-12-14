# Apty Android SDK

The Apty SDK adds in-app guidance to native Android apps (Jetpack Compose and Views): walkthroughs, tooltips, launchers, checklists, announcements, a help library and AI chat, all authored in Apty Studio without app releases.

This repository is the SDK's Maven repository. It is published automatically by Apty's release pipeline; please don't commit to it by hand.

## Install

In `settings.gradle.kts`:

```kotlin
dependencyResolutionManagement {
    repositories {
        google()
        mavenCentral()
        maven("https://raw.githubusercontent.com/aptyInc/apty-android-sdk/main/maven")
    }
}
```

In your app's `build.gradle.kts`:

```kotlin
dependencies {
    implementation("ai.apty:apty-android:1.0.0")
}
```

No token is needed to read the repository.

## Verify a release

Each release folder under `releases/<version>/` contains the `BUILD_ID`, the checksums, an SBOM (`sbom.json`) and the security gate report (`bank-gate-report.md`).

## Documentation and support

For integration steps, contact your Apty representative or visit https://apty.ai.

## License

Apty SDK License. See [LICENSE](LICENSE).
