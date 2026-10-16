# API Reference

The core types you'll use in nearly every program: `ConnectionProfile`,
`AuthMethod`, `SSHDispatcher`, and `BaseConnection` (the class every
vendor driver subclasses). Vendor-specific behavior beyond this shared
surface is documented on each driver's subclass — see
[`PLATFORMS.md`](https://github.com/stelicho/Swiftmiko/blob/main/PLATFORMS.md)
for the full list.

## Contents

- [ConnectionProfile](#connectionprofile)
- [AuthMethod](#authmethod)
- [SSHDispatcher](#sshdispatcher)
- [BaseConnection](#baseconnection)
- [Vendor subclasses](#vendor-subclasses)
- [Error handling](#error-handling)

## ConnectionProfile

A value type (`Sendable struct`) describing how to reach and
authenticate to a device. Defined in `Sources/BaseConnection.swift`.

| Field | Type | Default | Notes |
|---|---|---|---|
| `host` | `String` | — | Hostname or IP address. |
| `port` | `Int` | `22` | |
| `deviceType` | `String` | — | Selects the driver, e.g. `"cisco_ios"`. A `_telnet` or `_serial` suffix selects that transport instead of SSH. |
| `username` | `String` | — | |
| `auth` | [`AuthMethod`](#authmethod) | — | |
| `secret` | `String?` | `nil` | Enable-mode secret, if the platform needs one. |
| `connectionTimeout` | `TimeInterval` | `10` | |
| `authTimeout` | `TimeInterval` | `15` | |
| `bannerTimeout` | `TimeInterval` | `15` | |
| `readTimeout` | `TimeInterval` | `30` | Default per-read timeout; individual slow commands can override it via `sendCommand(readTimeout:)`. |
| `sessionTimeout` | `TimeInterval` | `60` | |
| `fastCli` | `Bool` | `true` | |
| `strictHostKeyChecking` | `Bool` | `false` | `false` accepts any host key unconditionally (lab/dev-friendly default). `true` verifies against `knownHostsPath` via `KnownHostsValidatingDelegate` — see `Sources/KnownHosts.swift`. |
| `knownHostsPath` | `String?` | `nil` | known_hosts file consulted when `strictHostKeyChecking` is `true`. `nil` defaults to `~/.ssh/known_hosts`. |
| `hostKeyPolicy` | `HostKeyPolicy` | `.rejectUnknown` | Governs only hosts with **no** existing known_hosts entry — `.rejectUnknown` refuses them, `.autoAdd` trusts-on-first-use. A host that *does* have an entry is always rejected if the presented key doesn't match it, regardless of this setting. |
| `allowAutoChange` | `Bool` | `false` | |
| `keepaliveInterval` | `Int` | `0` | |
| `returnCharacter` | `String` | `"\n"` | Appended when writing commands. |
| `responseReturnCharacter` | `String` | `"\n"` | |
| `globalDelayFactor` | `Double` | `1.0` | Multiplier applied to every internal settle-delay a driver requests. Equivalent to Netmiko's `global_delay_factor`. |
| `globalCmdVerify` | `Bool?` | `nil` | `nil` defers to the per-call default (`true`); set explicitly to override every call on this connection. |
| `allowedKeyExchangeAlgorithms` | `Set<String>?` | `nil` | Overrides the transport's default SSH key-exchange algorithms. |
| `disabledPublicKeyAlgorithms` | `Set<String>?` | `nil` | |
| `serialSettings` | `SerialSettings?` | `nil` | Used only for `_serial` device types; `nil` uses 9600 8N1. |
| `allowLegacyCiphers` | `Bool` | `false` | Opt-in fallback to legacy AES-CBC ciphers for SSH servers too old to offer AES-GCM. Only for lab/EOL gear you control — CBC-mode ciphers have known weaknesses. |

## AuthMethod

Defined in `Sources/Channel.swift`:

```swift
public enum AuthMethod: Sendable {
    case password(String)
    case keyFile(path: String, passphrase: String? = nil)
    case sshAgent
    case none
}
```

`keyFile` accepts an optional `passphrase:` for passphrase-protected
keys. `sshAgent` defers to a running SSH agent. There is currently no
`ssh_config_file`-style option — Swiftmiko talks to the transport
directly rather than shelling out to a system SSH client.

## SSHDispatcher

The entry point for opening connections. Defined in
`Sources/SSHDispatcher.swift`.

### `connectHandler(profile:autoConnect:)`

```swift
public static func connectHandler(
    profile: ConnectionProfile,
    autoConnect: Bool = true
) async throws -> BaseConnection
```

Looks up the registered driver for `profile.deviceType`, attaches the
correct transport channel (SSH, Telnet, or serial — inferred from a
`_telnet`/`_serial` suffix), and — unless `autoConnect` is `false` —
connects and runs session preparation before returning. Throws
`SwiftmikoError.connectionFailed` if `deviceType` isn't registered.

### `redispatch(_:deviceType:sessionPreparation:)`

```swift
public static func redispatch(
    _ connection: BaseConnection,
    deviceType: String,
    sessionPreparation: Bool = true
) async throws -> BaseConnection
```

Constructs a new driver instance for `deviceType` and transplants the
original connection's already-open channel onto it — no reconnect, no
re-authentication. Used for jumping through a terminal server onto a
different device type (see
[the terminal server example](Examples#terminal-server-and-redispatch)).
The returned connection owns the channel; stop using the one you
passed in.

### Other statics

| Member | Purpose |
|---|---|
| `platforms: [String]` | Every registered SSH/Telnet/serial `deviceType`. |
| `scpPlatforms: [String]` | Every `deviceType` with SCP support. |
| `sshDispatcher(deviceType:)` | Returns the raw connection factory for a device type, equivalent to Netmiko's `ssh_dispatcher`. |
| `makeFileTransfer(connection:...)` | Constructs a `FileTransfer` for SCP, equivalent to Netmiko's SCP `FileTransfer` dispatcher. |

### Registering or overriding a driver

`DispatcherRegistry.shared` lets you register a `deviceType` that has
no built-in driver yet, or override an existing one (e.g. to swap in a
test double):

```swift
await DispatcherRegistry.shared.registerConnection("some_new_device") {
    SomeDriverSSH(profile: $0, channelProvider: nioSSHChannelProvider)
}
```

A registration made this way takes priority over anything in
`SSHDispatcher.defaultConnectionFactories`.

## BaseConnection

The transport-neutral base class every vendor driver subclasses
(equivalent to Netmiko's `base_connection.py`). Defined in
`Sources/BaseConnection.swift`. Methods marked `open` are overridden
per-vendor where the CLI behaves differently; the signatures below are
the shared contract every driver honors.

### Lifecycle

| Method | Signature | Notes |
|---|---|---|
| `connect()` | `async throws` | Usually called for you by `SSHDispatcher.connectHandler`. |
| `disconnect()` | `async` | Closes the transport. Always call this when you're done with a connection. |
| `isAlive()` | `async -> Bool` | Whether the underlying channel is still open. |

### Sending commands

```swift
open func sendCommand(
    _ command: String,
    readTimeout: TimeInterval? = nil,
    expectString: String? = nil,
    stripPrompt: Bool = true,
    stripCommand: Bool = true,
    cmdVerify: Bool = true,
    autoFindPrompt: Bool = true
) async throws -> String
```

Writes the command, then waits for the device's prompt to reappear
(or for `expectString`, a regex, if supplied instead) before
returning. Strips the echoed command and trailing prompt from the
output by default.

```swift
@discardableResult
open func sendCommandTiming(
    _ command: String,
    readTimeout: TimeInterval = 2.0,
    expectString: String? = nil,
    stripPrompt: Bool = true,
    stripCommand: Bool = true,
    cmdVerify: Bool = true
) async throws -> String
```

A purely delay-based send — waits a fixed amount of time rather than
for a prompt match. Use it for interactive prompts that don't cleanly
match a pattern (Netmiko's `send_command_timing`).

```swift
@discardableResult
open func sendMultiline(
    _ commands: [String],
    expectString: String
) async throws -> String
```

Sends several commands, each waiting for the same shared
`expectString`. Doesn't assume config mode, unlike `sendConfigSet`.

### Configuration changes

```swift
@discardableResult
open func sendConfigSet(
    _ commands: [String],
    exitConfigMode: Bool = true,
    readTimeout: TimeInterval? = nil,
    maxLoops: Int? = nil,
    stripPrompt: Bool = false,
    stripCommand: Bool = false,
    configModeCommand: String? = nil,
    cmdVerify: Bool = true,
    enterConfigMode: Bool = true,
    errorPattern: String = "",
    terminator: String = "#",
    bypassCommands: String? = nil
) async throws -> String
```

Enters config mode, runs each command in `commands` in order, and
exits config mode again — all by default. Pass a non-empty
`errorPattern` to have it throw `SwiftmikoError.commandFailed` as soon
as any command's output matches. Throws
`SwiftmikoError.configModeNotSupported` on platforms without a config
mode.

Persisting the change (Cisco's `write memory` / `copy run start`) is a
separate step — see `saveConfig()` below.

### Prompt and mode

| Method | Notes |
|---|---|
| `findPrompt(delay:pattern:) async throws -> String` | Returns the device's current prompt. |
| `setBasePrompt(primaryTerminator:altTerminator:delay:pattern:) async throws` | Detects and caches the base prompt; called automatically during session preparation. |
| `sessionPreparation() async throws` | Disables paging and detects the base prompt. Runs automatically inside `connectHandler`. |
| `disablePaging(command:delay:cmdVerify:pattern:) async throws -> String` | `open` — throws `SwiftmikoError.notImplemented` unless a driver overrides it. |
| `enterEnableMode(secret:command:pattern:enablePattern:checkState:caseInsensitive:defaultUsername:) async throws -> String` | `open` — base implementation throws `notImplemented`; vendor drivers with a privileged mode override it (e.g. `CiscoBaseConnection`). |
| `isInEnableMode(checkString:) async throws -> Bool` | |
| `exitEnableMode(exitCommand:) async throws -> String` | |
| `enterConfigMode(command:pattern:dotAll:) async throws -> String` | Throws `configModeNotSupported` if the platform has no config mode. |
| `exitConfigMode(exitConfig:pattern:) async throws -> String` | |
| `isInConfigMode(checkString:) async throws -> Bool` | |

### Low-level channel access

Reach for these only when the higher-level helpers above don't fit
your interaction:

| Method | Notes |
|---|---|
| `writeChannel(_:) async throws` | Writes raw data to the transport. |
| `readChannel() async throws -> String` | Reads whatever is currently available. |
| `readChannelTiming(readTimeout:) async throws -> String` | |
| `readUntilPrompt(...) async throws -> String` | |
| `readUntilPromptOrPattern(...) async throws -> String` | |
| `readUntilPattern(...) async throws -> String` | |
| `clearBuffer() async throws` | |

## Vendor subclasses

`connectHandler` returns a plain `BaseConnection`. Behavior specific
to a vendor family — things Netmiko models with mixins — lives on
that family's subclass, and you'll need to downcast to reach it:

```swift
// cisco_ios resolves to CiscoIOSSSH, a CiscoBaseConnection subclass —
// saveConfig() is declared there, one level below BaseConnection.
let connection = try await SSHDispatcher.connectHandler(profile: profile) as! CiscoBaseConnection

var output = try await connection.sendConfigSet(["logging buffered 100000"])
output += try await connection.saveConfig()
await connection.disconnect()
```

`CiscoBaseConnection` (`Sources/CiscoBaseConnection.swift`) adds
`saveConfig()`, and overrides
`enterEnableMode`/`exitEnableMode`/`exitConfigMode` for the Cisco
family. Commit-based platforms — Cisco XR (`CiscoXrBase`), Juniper
Junos (`JuniperSSH`), and Palo Alto PAN-OS (`PaloAltoPanosBase`) — each
declare their own `commit()` instead of using `saveConfig()`; check
[`PLATFORMS.md`](https://github.com/stelicho/Swiftmiko/blob/main/PLATFORMS.md)
before relying on a given driver's surface beyond the `BaseConnection`
contract.

## Error handling

`SwiftmikoError` (`Sources/Exceptions.swift`) is the error type thrown
across the library:

| Case | When |
|---|---|
| `connectionFailed(String)` | Unknown `deviceType`, or the transport failed to open. |
| `authenticationFailed(String)` | Credentials were rejected. |
| `timeout(String)` | A read exceeded its timeout. |
| `noConnection` | An operation was attempted with no open channel. |
| `configModeNotSupported` | `enterConfigMode`/`sendConfigSet` called on a platform without a config mode. |
| `unexpectedPrompt(String)` | Prompt detection didn't find what it expected. |
| `commandFailed(String)` | A `sendConfigSet` command matched a supplied `errorPattern`. |
| `invalidArgument(String)` | Caller passed an invalid parameter. |
| `notImplemented(String)` | An `open` hook (e.g. `enterEnableMode`, `disablePaging`) has no override for this driver yet. |
| `channelClosed` | The transport closed unexpectedly. |
| `alreadyConnected` | `connect()` called twice on the same instance. |
| `scpTransferFailed(String)` | SCP transfer or verification failed. |
| `promptDetectionFailed(String)` | Base prompt detection failed outright. |

`SwiftmikoError` conforms to `LocalizedError`, so
`error.localizedDescription` gives a readable message for each case.
