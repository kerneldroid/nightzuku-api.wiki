# Getting Started

## 1. Gradle Dependencies

Artifacts are published under group `io.github.kerneldroid` (current version: `13.2.2`, `minSdk = 25`, `compileSdk = 37`, Java 21).

```kotlin
repositories {
    mavenCentral()
}

dependencies {
    // Native NightClient + legacy Shizuku compatibility (pulls :aidl and :shared)
    implementation("io.github.kerneldroid:api:13.2.2")

    // Dual-wire ContentProvider (pulls :api)
    implementation("io.github.kerneldroid:provider:13.2.2")

    // Optional: interactive PTY shell + native setsid process-group spawner
    implementation("io.github.kerneldroid:rish:13.2.2")
}
```

### GitHub Packages Mirror

GitHub Packages requires authentication even for public repositories (`read:packages` scope):

```kotlin
repositories {
    maven {
        url = uri("https://maven.pkg.github.com/kerneldroid/nightzuku-api")
        credentials {
            username = System.getenv("GITHUB_ACTOR") ?: "your-username"
            password = System.getenv("GITHUB_TOKEN")
        }
    }
}
```

### Local Development

```bash
./gradlew publishToMavenLocal
```

## 2. Manifest Configuration

Declare the API permission and register `NightProvider` (or `ShizukuProvider`). Listing both `.nightzuku` and `.shizuku` authorities enables native `NightProtocol` v2 with automatic fallback to legacy Shizuku managers.

```xml
<manifest xmlns:android="http://schemas.android.com/apk/res/android">

    <uses-permission android:name="kerneldroid.nightzuku.permission.API" />
    <!-- Optional: include if you also target legacy Shizuku managers -->
    <uses-permission android:name="moe.shizuku.manager.permission.API_V23" />

    <application>
        <provider
            android:name="kerneldroid.nightzuku.api.NightProvider"
            android:authorities="${applicationId}.nightzuku;${applicationId}.shizuku"
            android:enabled="true"
            android:exported="true"
            android:multiprocess="false"
            android:permission="android.permission.INTERACT_ACROSS_USERS_FULL" />
    </application>
</manifest>
```

`ShizukuProvider.attachInfo()` enforces `android:exported="true"` and `android:multiprocess="false"` at startup.

## 3. Multi-Process Apps

In `Application.onCreate()`:

```kotlin
val isProviderProcess = /* compare current process name with manifest provider process */
ShizukuProvider.enableMultiProcessSupport(isProviderProcess)

if (!isProviderProcess) {
    ShizukuProvider.requestBinderForNonProviderProcess(this)
}
```

When enabled, the provider process broadcasts an empty package-scoped signal (`ACTION_NIGHT_BINDER_RECEIVED` / `ACTION_BINDER_RECEIVED`) without embedding any Binder in the Intent. Secondary processes pull the live binder from their own verified provider authority.

## 4. R8 / ProGuard

Consumer keep rules are bundled automatically via `consumer-rules.pro`:
- `:provider` keeps `moe.shizuku.api.BinderContainer` and its `CREATOR`.
- `:rish` keeps native JNI targets on `rikka.rish.RishHost` and `rikka.rish.RishTerminal`.
