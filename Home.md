# Nightzuku API Developer Wiki

Technical reference for integrating with [Nightzuku](https://github.com/kerneldroid/Nightzuku) via `io.github.kerneldroid` (`v13.2.2`).

## Pages

- **[Getting Started](Getting-Started)** — Maven Central / GitHub Packages setup, `AndroidManifest.xml`, multi-process support, R8 rules.
- **[Client API](Client-API)** — `NightClient`, `NightSession`, `NightDiagnostics`, `execFast`, `execAsync`, `newProcess`, `NightBinderWrapper`, `NightSystemProperties`, and `Shizuku` compatibility.
- **[UserService](UserService)** — Privileged bound services (`bindUserService`, `peekUserService`, `unbindUserService`, lifecycle, security).
- **[Protocol & Wire Format](Protocol-and-Wire-Format)** — `NightProtocol` v2 transactions, capability masks, `LargeExecCodec` (FD pipe up to 4 MiB), `LegacyParcelCodec`, and provider methods.
- **[Server & Rish](Server-and-Rish)** — `:server-shared`, standalone `:server` runtime, `:rish` Rust PTY/process-group bridge, and local build/test commands.

## Module Map

| Module | Namespace | Key Entrypoints |
| :--- | :--- | :--- |
| `:api` | `rikka.shizuku.api` | `NightClient`, `NightSession`, `NightDiagnostics`, `NightBinderWrapper`, `NightSystemProperties`, `Shizuku`, `ShizukuRemoteProcess`, `SystemServiceHelper` |
| `:provider` | `rikka.shizuku.provider` | `NightProvider`, `ShizukuProvider`, `BinderContainer` |
| `:shared` | `rikka.shizuku.shared` | `NightProtocol`, `LargeExecCodec`, `LegacyParcelCodec`, `ShizukuApiConstants` |
| `:aidl` | `rikka.shizuku.aidl` | `IShizukuService`, `IShizukuApplication`, `IShizukuServiceConnection`, `IRemoteProcess` |
| `:rish` | `rikka.rish` | `Rish`, `RishHost`, `RishTerminal`, `RishService`, `RishConfig` (`librish.so`) |
| `:server-shared` | `rikka.shizuku.server` | `Service`, `NightServiceEndpoint`, `ClientManager`, `ConfigManager`, `UserServiceManager`, `RemoteProcessHolder`, `TransactGuard` |
| `:server` | `rikka.shizuku.server.runtime` | `NightzukuServerService`, `ServerStarter`, `ProviderBinderClient`, `ServerConfig` |
