# Protocol & Wire Format

## `NightProtocol` v2

- **Service descriptor:** `kerneldroid.nightzuku.INightService`
- **Callback descriptor:** `kerneldroid.nightzuku.INightCallback`
- **Protocol versions:** `PROTOCOL_VERSION = 2`, `MIN_PROTOCOL_VERSION = 2`

### Handshake (`TRANSACTION_ATTACH`)

Request: `(callbackBinder: IBinder?, clientProtocolVersion: Int, packageName: String)`  
Reply:
- `status: Int` (`ATTACH_STATUS_OK = 0`, `CLIENT_TOO_OLD = 1`, `SERVER_TOO_OLD = 2`)
- `serverProtocolVersion: Int`, `serverMinProtocolVersion: Int`
- If `OK`: `serverUid: Int`, `grantState: Int` (`0` undetermined / `1` granted / `2` denied), `capabilities: Int`, `seContext: String?`

### Service Transaction Codes (`FIRST_CALL_TRANSACTION + N`)

| Offset | Constant | Direction / Notes |
| :--- | :--- | :--- |
| `+1` | `TRANSACTION_ATTACH` | Sync handshake; verifies `packageName` belongs to `callingUid` |
| `+2` | `TRANSACTION_TRANSACT_REMOTE` | Proxies `(targetBinder, code, flags, payload...)`; blocks self/server binders |
| `+3` / `+19` | `TRANSACTION_EXEC_FAST` / `_FD` | Sync bounded command exec (inline or `LargeExecCodec` PFD) |
| `+4` / `+5` | `TRANSACTION_CHECK_PERMISSION` / `REQUEST_PERMISSION` | Query/request client grant |
| `+6` / `+7` | `TRANSACTION_GET_SYSTEM_PROPERTY` / `SET_SYSTEM_PROPERTY` | Requires `CAP_SYSTEM_PROPS` |
| `+8` | `TRANSACTION_CLAIM_USER_SERVICE` | Privileged starter UID only |
| `+9` / `+10` | `TRANSACTION_GET_UID_CAPABILITIES` / `SET_UID_CAPABILITIES` | Manager only |
| `+11` / `+12` | `TRANSACTION_GET_ACCESS_PAUSED` / `SET_ACCESS_PAUSED` | Manager only |
| `+13` | `TRANSACTION_GET_SERVER_DIAGNOSTICS` | Returns `Bundle` with server status and cmdline transport limits |
| `+14` / `+15` | `TRANSACTION_ADD_USER_SERVICE` / `REMOVE_USER_SERVICE` | Requires `CAP_USER_SERVICE` |
| `+16` / `+21` | `TRANSACTION_NEW_PROCESS` / `_FD` | Returns `IRemoteProcess` + optional `exitPipe` read FD |
| `+17` / `+20` | `TRANSACTION_EXEC_ASYNC` / `_FD` | `FLAG_ONEWAY`; includes explicit `Process.myPid()` hint |
| `+18` | `TRANSACTION_CANCEL_EXEC` | `FLAG_ONEWAY`; kills remote process group, reports exit `137` |

### Callback Transaction Codes (`INightCallback`, `FLAG_ONEWAY`)

| Offset | Constant | Payload |
| :--- | :--- | :--- |
| `+1` | `CALLBACK_ON_PERMISSION_CHANGED` | `(allowed: Int, rationale: Int, capabilities: Int)` |
| `+2` | `CALLBACK_ON_REQUEST_PERMISSION_RESULT` | `(requestCode: Int, allowed: Int, capabilities: Int)` |
| `+3` | `CALLBACK_ON_EXEC_RESULT` | `(callId: Long, exitCode: Int, timedOut: Int, stdout: ByteArray, stderr: ByteArray)` |

## `LargeExecCodec` (FD-Pipe Transport)

Payloads exceeding `EXEC_INLINE_PARCEL_THRESHOLD_BYTES` (256 KiB) are serialized over `ParcelFileDescriptor.createPipe()` by a background writer thread up to `EXEC_MAX_CMDLINE_BYTES` (4 MiB), avoiding Android's 1 MiB Binder transaction buffer limit.

Binary layout (big-endian `DataOutputStream`):
1. `magic: Int` (`0x4E5A4558`, `"NZEX"`)
2. `version: Int` (`1`)
3. `cmd`: `count: Int` (`1..65536`), followed by `count` entries of `(utf8Len: Int, utf8Bytes)`
4. `hasEnv: Byte` (`0`/`1`), optional `env` string array
5. `hasDir: Byte` (`0`/`1`), optional `(utf8Len: Int, utf8Bytes)`

Decoder enforces both item count (`MAX_ARRAY_ITEMS = 65_536`) and cumulative byte budget (including 4-byte length headers) against `EXEC_MAX_CMDLINE_BYTES`.

## `LegacyParcelCodec`

Zero-stub `Parcel` encoder/decoder for `moe.shizuku.api.BinderContainer` (`moe.shizuku.privileged.api.intent.extra.BINDER`). Inspects raw `Bundle` bytes before unparceling (supporting both pre-API-33 and API 33+ lazy `VAL_PARCELABLE` size prefixes) so server/starter processes never need `BinderContainer` on their classpath.

## ContentProvider Contract (`ShizukuProvider` / `NightProvider`)

| Method | Caller Guard | Purpose |
| :--- | :--- | :--- |
| `sendNightBinder` / `sendBinder` | `callingUid in {0, 2000, myUid()}` | Server pushes live binder into client process |
| `getNightBinder` / `getBinder` | `callingUid in {0, 2000, myUid()}` | Secondary process pulls cached binder from own provider |
| `requestNightBinder` / `requestBinder` | Caller holds `kerneldroid.nightzuku.permission.API` (or `API_V23`) | Proactive pull from `NightClient.connectFast()`; invokes `onBinderRequested(...)` hook if uncached |
