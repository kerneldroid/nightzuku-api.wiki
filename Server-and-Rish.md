# Server & Rish

## `:server-shared`

Embeddable privileged server abstractions used by both the Nightzuku Manager APK and the standalone `:server` runtime:

- **`Service`** (`IShizukuService.Stub`): Permission/capability enforcement, 5-minute prompt ledger (`openPrompts`), `transactRemote` target validation, `newProcess`, `attachApplication` (v13+ only), `dispatchPermissionConfirmationResult`, `getFlagsForUid`/`updateFlagsForUid`.
- **`NightServiceEndpoint`**: Flat-Parcel `INightService` handler, per-client `(uid, pid, callId)` async exec tracking, bounded 256 KiB output capture, oneway PID resolution, `LargeExecCodec` FD decoding.
- **`RemoteProcessHolder`**: Wraps either a `RishHost.SpawnedProcessGroup` or JVM `Process`, owns a kernel `exitPipe`, writes the 4-byte big-endian exit code on termination, and kills the entire process group (`Os.kill(-pid, SIGKILL)`) on `destroy()` or owner binder death.
- **`TransactGuard`**: Blocks self-referential binder forwarding (rejects server binders and `INightService`/`IShizukuService` descriptors) and enforces per-UID capability masks + global access pause.
- **`ClientManager` / `ConfigManager` / `UserServiceManager`**: Thread-safe client registry, atomic JSON config persistence (`JsonConfigManager`), and hardened `UserService` lifecycle.

## `:server` (Standalone Runtime)

A self-contained `app_process` server with no Android UI:

- **`NightzukuServerService.main(args)`**: Prepares the main `Looper`, pins the manager signing baseline, publishes both legacy and Night binders to the manager provider via `ProviderBinderClient`, and enters `Looper.loop()`.
- **`ServerStarter`**: `app_process` entrypoint for `UserService` processes.
- **`ServerConfig`**: Reads deployment configuration from system properties (`nightzuku.manager.package`, `nightzuku.config.path`, `shizuku.library.path`, etc.).

## `:rish` (Rust PTY & Process-Group Bridge)

Backed by `librish.so` (`rust/rish`, Rust Edition 2024):

- **Interactive PTY shell:** `Rish`, `RishHost`, `RishTerminal`, `RishService`, `RishConfig`. Uses an async-signal-safe `SIGWINCH` self-pipe and `ProcessExitGate` (`Mutex` + `Condvar`) for clean terminal teardown.
- **Process-group spawner:** `RishHost.nativeSpawnGroup(cmd, env, dir)` forks a child in its own session (`setsid`, `pgid == pid`) with `O_CLOEXEC` stdio pipes and an exec-error status pipe for immediate `ENOENT`/`EACCES` reporting.

## Building & Testing from Source

Requirements:
- JDK 21
- Android SDK 37 (`platforms;android-37.0`, `build-tools;37.0.0`, `ndk;29.0.14206865`)
- Rust 1.85+ with `aarch64-linux-android`, `armv7-linux-androideabi`, `i686-linux-android`, `x86_64-linux-android` targets and `cargo-ndk`

```bash
cp local.properties.example local.properties   # set sdk.dir

# JVM & Robolectric unit tests across all modules
./gradlew testDebugUnitTest

# Rust native unit tests
cargo test --manifest-path rust/Cargo.toml --locked

# Full build & local Maven publish
./gradlew build publishToMavenLocal
```
