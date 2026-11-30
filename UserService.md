# UserService

A `UserService` runs your own `Binder` service class inside a separate privileged `app_process` owned by the server UID (`root` or `shell`), using your app's APK classpath.

## 1. Implement the Service Class

```kotlin
class MyPrivilegedService : IMyPrivilegedService.Stub {

    // Either a no-arg constructor or a single Context constructor is supported
    constructor() : super()
    constructor(context: Context) : super()

    override fun destroy() {
        // Invoked by UserServiceManager via transaction 16777114 (USER_SERVICE_TRANSACTION_destroy)
        kotlin.system.exitProcess(0)
    }

    override fun doPrivilegedWork(): String = "uid=${android.os.Process.myUid()}"
}
```

In your AIDL interface, declare `void destroy() = 16777114;` (`ShizukuApiConstants.USER_SERVICE_TRANSACTION_destroy`).

## 2. Configure `UserServiceArgs`

```kotlin
val args = Shizuku.UserServiceArgs(ComponentName(context, MyPrivilegedService::class.java))
    .daemon(false)                     // true = survives after all clients disconnect; false = auto-stops
    .processNameSuffix("privileged")   // required; process name becomes "<pkg>:<suffix>"
    .tag("main")                       // optional key differentiator for multiple instances of same class
    .version(BuildConfig.VERSION_CODE) // mismatch replaces older running instance
    .debuggable(BuildConfig.DEBUG)
    .use32BitAppProcess(false)
```

`processNameSuffix` must be non-null (`forAdd()` validates it).

## 3. Bind, Peek, and Unbind

```kotlin
val conn = object : ServiceConnection {
    override fun onServiceConnected(name: ComponentName?, service: IBinder?) {
        val api = IMyPrivilegedService.Stub.asInterface(service)
    }
    override fun onServiceDisconnected(name: ComponentName?) {
        // Service died or was removed
    }
}

// Start (if not running) and bind; requires CAP_USER_SERVICE
NightClient.bindUserService(args, conn)

// Check if already running without spawning
val peekResult = NightClient.peekUserService(args, conn)
// >= 0: running (versionCode on v13+), USER_SERVICE_RESULT_NOT_RUNNING (-1): not running

// Disconnect this ServiceConnection (keeps daemon alive if daemon=true)
NightClient.unbindUserService(args, conn, remove = false)

// Stop and remove the UserService record completely
NightClient.unbindUserService(args, conn, remove = true)
```

## Lifecycle & Security Guarantees

- **Per-user isolation:** Records are keyed by `$userId:$packageName:${tag ?: className}` with pinned `ownerUid`.
- **Signing baseline verification:** `UserServiceManager` captures the APK signing certificate snapshot at creation and refuses to reuse an existing record if the package is reinstalled with a different signer.
- **Launch token claim:** The spawned starter process must claim its one-time launch token (`TRANSACTION_CLAIM_USER_SERVICE`) from the privileged UID; `HostProcess` records its `/proc/<pid>/stat` identity for guaranteed kill fallback (`HOST_KILL_GRACE_MILLIS = 3000 ms`).
- **Spawn retries & timeout:** Up to 3 spawn attempts (`MAX_SPAWN_RETRIES = 3`, 15 s command timeout, 30 s attach timeout). Failed spawns clean up the record and notify callbacks via `died()`.
- **Global access pause:** Enabling access pause immediately tears down all running `UserService` records and blocks new `addUserService` calls.
