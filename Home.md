# Swiftmiko

A native Swift port of [Netmiko](https://github.com/ktbyers/netmiko) —
one consistent async API for SSH/Telnet automation across 150+ network
vendor CLIs, from Cisco IOS to Juniper JunOS to MikroTik RouterOS and
far beyond.

> ⚠️ **Pre-alpha status.** Swiftmiko is under active development and
> has not yet been verified end-to-end against real or emulated
> hardware for every driver. APIs may change without notice until the
> first tagged release. See
> [`PLATFORMS.md`](https://github.com/stelicho/Swiftmiko/blob/main/PLATFORMS.md)
> in the repository root for current per-platform testing status.

## What is Swiftmiko?

Swiftmiko brings Netmiko's device-abstraction model to Swift: one
consistent API — `connect()`, `sendCommand(_:)`, `sendConfigSet(_:)`,
`enterEnableMode(secret:)` — across the entire supported vendor list,
so you write the same code whether you're talking to a Cisco switch
or a Juniper router. If you already know Netmiko, Swiftmiko should
feel immediately familiar; if you're coming from Swift, it should feel
like a normal, modern async Swift library built on
[SwiftNIO](https://github.com/apple/swift-nio).

```swift
import Swiftmiko

let profile = ConnectionProfile(
    host: "192.168.1.1",
    deviceType: "cisco_ios",
    username: "admin",
    auth: .password("changeme")
)

let connection = try await SSHDispatcher.connectHandler(profile: profile)
try await connection.enterEnableMode(secret: "enablepass")
let output = try await connection.sendCommand("show version")
print(output)
await connection.disconnect()
```

## Why a Swift port?

Swiftmiko is a from-scratch reimplementation, not a wrapper or
bridge — there is no Python runtime involved anywhere. Every driver
was translated by hand from Netmiko's actual source, preserving
vendor-specific quirks and workarounds, so behavior that hasn't been
validated against real hardware isn't silently "fixed" along the way.
It's cross-platform — macOS, iOS, iPadOS, Linux, and Windows — built on
native `async`/`await` (no Combine) and a transport layer on top of
SwiftNIO instead of shelling out to a system SSH client.

## Where to next

- **[[Getting Started]]** — install the package, meet `ConnectionProfile`, and make your first connection.
- **[[API Reference]]** — `ConnectionProfile`, `AuthMethod`, `SSHDispatcher`, `BaseConnection`, and error handling.
- **[[Examples]]** — enable mode, config changes, SSH keys, session logging, SCP, autodetection, terminal servers, and the runnable example apps under `Examples/` (SwiftUI apps, plus a couple of standalone packages that also run on Linux and Windows).

## Requirements at a glance

- Swift 6.1+ (swift-nio / swift-crypto's manifests require it)
- macOS 14+, iOS 16+, iPadOS 16+, Linux, or Windows (library target)
- Xcode 16+ if you're on an Apple platform
- Swift Package Manager

## More documentation in the repository

This wiki covers day-to-day library usage. For everything else, see
the markdown docs in the repository root:

- [`PLATFORMS.md`](https://github.com/stelicho/Swiftmiko/blob/main/PLATFORMS.md) — full list of supported device types and their testing status
- [`EXAMPLES.md`](https://github.com/stelicho/Swiftmiko/blob/main/EXAMPLES.md) — the complete, continuously updated example set the [[Examples]] page here is drawn from
- [`VENDOR.md`](https://github.com/stelicho/Swiftmiko/blob/main/VENDOR.md) — how to add a new vendor driver
- [`TESTING.md`](https://github.com/stelicho/Swiftmiko/blob/main/TESTING.md) — the test suite and how to verify a platform against real/emulated hardware
- [`ENCRYPTION_HANDLING.md`](https://github.com/stelicho/Swiftmiko/blob/main/ENCRYPTION_HANDLING.md) — encrypting credentials in `.swiftmiko.yml` for the CLI tools
- [`COMMON_ISSUES.md`](https://github.com/stelicho/Swiftmiko/blob/main/COMMON_ISSUES.md) — FAQ and known gaps

---

Swiftmiko is MIT licensed. Full credit to [Kirk Byers](https://github.com/ktbyers)
and the Netmiko community — this project exists because that one does.
