# Client API

`kerneldroid.nightzuku.api.NightClient` is the primary client entrypoint. It uses flat `Parcel` transactions (`NightProtocol` v2) and stores connection state in an atomic `NightSession` snapshot.

## Connection & Lifecycle

```kotlin
// Optional proactive pull (queries own NightProvider/ShizukuProvider, then manager)
val connected = NightClient.connectFast(context)

// Race-free sticky registration (dispatches immediately if binder is already live)
NightClient.addBinderReceivedListenerSticky {
    val session: NightSession? = NightClient.getSession()
    // session.serverUid (0 = root, 2000 = adb shell), session.serverVersion, session.capabilities
}

NightClient.addBinderDeadListener {
    // Server stopped or died; pending execAsync calls fail with RemoteException
}

NightClient.addDiagnosticsListener { diag ->
    when (diag) {
        is NightDiagnostics.Idle -> {}
        is NightDiagnostics.Connected -> {}
        is NightDiagnostics.Incompatible -> {} // clientVersion, serverVersion, serverMinVersion, status
        is NightDiagnostics.Disconnected -> {}
    }
}
```

Listeners accept an optional `Handler`; when omitted, callbacks dispatch on the main `Looper`.

## Permissions & Capabilities

```kotlin
NightClient.addPermissionResultListener { requestCode, grantResult, capabilities ->
    val granted = grantResult == PackageManager.PERMISSION_GRANTED
}

if (NightClient.checkSelfPermission() != PackageManager.PERMISSION_GRANTED) {
    NightClient.requestPermission(1001)
}
```

`checkSelfPermission()` verifies `binder.pingBinder()` before returning a cached `PERMISSION_GRANTED`.

Fine-grained capability bitmasks (`NightProtocol`):

| Constant | Bit | Gates |
| :--- | :--- | :--- |
| `CAP_SHELL_EXEC` | `1 shl 8` | `execFast`, `execAsync`, `newProcess` |
| `CAP_BINDER_PROXY` | `1 shl 9` | `transactRemote` / `NightBinderWrapper` |
| `CAP_USER_SERVICE` | `1 shl 10` | `bindUserService`, `peekUserService`, `unbindUserService` |
| `CAP_SYSTEM_PROPS` | `1 shl 11` | `getSystemProperty`, `setSystemProperty`, `NightSystemProperties` |

Check with `NightClient.hasCapability(NightProtocol.CAP_SHELL_EXEC)`.

## Command Execution

### 1. Synchronous One-Shot (`execFast`)

```kotlin
val res: NightClient.ExecResult = NightClient.execFast(
    cmd = arrayOf("/system/bin/sh", "-c", "id"),
    env = null,
    dir = null,
    timeoutMs = NightProtocol.EXEC_FAST_DEFAULT_TIMEOUT_MS // 30_000 ms (server clamps 100..300_000 ms)
)
// res.exitCode, res.timedOut, res.stdout, res.stderr, res.outputText, res.errorText
```

- Output is bounded to `EXEC_FAST_MAX_OUTPUT_BYTES` (256 KiB per stream).
- Commands larger than `EXEC_INLINE_PARCEL_THRESHOLD_BYTES` (256 KiB) are automatically streamed over an OS pipe (`LargeExecCodec`, up to `EXEC_MAX_CMDLINE_BYTES` = 4 MiB). Query `NightClient.getMaxAppProcessCmdlineBytes()` for server support.

### 2. Non-Blocking Async (`execAsync` / `execAsyncFuture`)

Dispatches over `IBinder.FLAG_ONEWAY` and returns results via `INightCallback` without blocking client or server Binder threads:

```kotlin
// Coroutines (requires kotlinx-coroutines-core on app classpath)
val res = NightClient.execAsync(arrayOf("pm", "list", "packages"))

// Java / CompletableFuture
val future = NightClient.execAsyncFuture(arrayOf("sleep", "60"))
future.cancel(true) // sends oneway TRANSACTION_CANCEL_EXEC -> kills remote process group
```

### 3. Streaming Process (`newProcess`)

```kotlin
val proc: ShizukuRemoteProcess = NightClient.newProcess(arrayOf("logcat", "-d"))
val output = proc.inputStream.bufferedReader().readText()
val code = proc.waitFor() // waits on kernel exitPipe[0] via Os.poll (0 Binder polling)
```

`ShizukuRemoteProcess` also supports `waitForTimeout(timeout, unit)`, `alive()`, `exitValue()`, `destroy()` (kills the entire process group via `SIGKILL`), and `Parcelable`.

## System Service Binder Proxy & System Properties

```kotlin
val raw = SystemServiceHelper.getSystemService("package")!!
val wrapped = NightBinderWrapper(raw)
// Pass wrapped to IPackageManager.Stub.asInterface(wrapped)

val sdk = NightSystemProperties.getInt("ro.build.version.sdk", 0)
NightSystemProperties.set("debug.example.prop", "1")
```

`NightBinderWrapper` routes transactions through `NightClient.transactRemote(...)` and falls back to `Shizuku.transactRemote(...)` if only the legacy wire is active.

## Legacy Shizuku Compatibility (`rikka.shizuku.Shizuku`)

Existing Shizuku v13+ client code continues to work unchanged via `rikka.shizuku.Shizuku`, `ShizukuBinderWrapper`, `ShizukuSystemProperties`, and `ShizukuRemoteProcess`. When only the native Night wire is connected, `Shizuku` methods (`newProcess`, `bindUserService`, `peekUserService`, `unbindUserService`, `checkSelfPermission`, `requestPermission`, `getUid`, `getVersion`, `getSELinuxContext`) transparently delegate to `NightClient`.
