# Apty Android SDK

Apty's SDK for native Android apps, published as a Maven repository in this GitHub repository. No token or account is
needed to read it.

## Requirements

- minSdk 26 or higher; compileSdk 35 or higher.
- Kotlin 2.2 or newer (tested with 2.2.10, the Android Gradle Plugin 9.5's built-in Kotlin, and 2.4.21). The SDK asks
  for kotlin-stdlib 2.2.0; your app's newer stdlib wins.
- Java 17 bytecode. Permissions: `INTERNET` only.
- An app built with Jetpack Compose or Android Views (React Native apps use Apty's React Native SDK).

## Install

```kotlin
// settings.gradle.kts
dependencyResolutionManagement {
    repositories {
        maven("https://raw.githubusercontent.com/aptyInc/apty-android-sdk/main/maven")
    }
}

// app/build.gradle.kts
dependencies {
    implementation("ai.apty:apty-android:1.0.0")
}
```

Groovy `settings.gradle`: add `maven { url 'https://raw.githubusercontent.com/aptyInc/apty-android-sdk/main/maven' }`
inside `dependencyResolutionManagement.repositories`.

Optional: limit the repository to Apty's artifacts, so Gradle never asks it for anything else.

```kotlin
maven("https://raw.githubusercontent.com/aptyInc/apty-android-sdk/main/maven") {
    content { includeGroup("ai.apty") }
}
```

The repository holds three artifacts, all in the `ai.apty` group:

| Artifact                                | What it is                                                                                                                                                                                                      |
| --------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `ai.apty:apty-android`                  | the SDK                                                                                                                                                                                                         |
| `ai.apty:apty-android-core`             | its screen-capture library (fetched by Gradle on its own)                                                                                                                                                       |
| `ai.apty:quickjs-wrapper-android:3.2.3` | a repack of `wang.harlon.quickjs:wrapper-android:3.2.3` without its test scripts and with consumer rules scoped to `com.whl.quickjs.**`; native code byte-identical (see `META-INF/APTY-REPACK.txt` in the AAR) |

The repack declares the upstream wrapper's Gradle capability. An app that also depends on
`wang.harlon.quickjs:wrapper-android` gets Gradle's capability-conflict error; remove the upstream dependency.

## Start the SDK

Call `Apty.start` once, in your `Application.onCreate`:

```kotlin
class MyApplication : Application() {
    override fun onCreate() {
        super.onCreate()
        Apty.start(
            this,
            tenantId = "<tenant id>",
            applicationId = "<application id>",
            contentUrl = "https://<content host>",
            serverUrl = "https://<server host>",
        )
    }
}
```

Apty Studio's Installs page shows this with your values, plus the pairing-link intent filter and the optional
`Apty.identify` call. Your Apty team can share the full integration guide (arguments, links, MDM keys, bank mode,
what is captured and the security checklist).

## Verify what you install

Every release keeps its evidence under `releases/<version>/`:

- `BUILD_ID`: the build's identity (source tree, bundled runtime, version file and repack hashes);
- `sbom.json`: CycloneDX 1.5 SBOM of the SDK and every release dependency, with SHA-256 hashes;
- `release-checks-report.md` and `report.json`: the release artifact checks run on these exact AARs.

Each file under `maven/` has `.md5`, `.sha1`, `.sha256` and `.sha512` checksums, and each release is an annotated
git tag (`1.0.0`). Gradle's dependency verification (`gradle/verification-metadata.xml`) can pin the SHA-256s; while
`1.0.0` can still move (below), a move fails a pinned build until you regenerate the file on purpose. The artifacts
are not PGP-signed.

## Version 1.0.0 can move

Until the first production release, a new development build may republish `1.0.0` (the tag moves and
`releases/1.0.0/BUILD_ID` changes). Gradle caches a fixed version and does not look again, and
`cacheChangingModulesFor` does not apply to fixed versions. To pick up a new build, run once with
`--refresh-dependencies`.

## Licence

See [LICENSE](LICENSE). The QuickJS wrapper repack is Apache-2.0 (its POM and `META-INF/APTY-REPACK.txt`).
