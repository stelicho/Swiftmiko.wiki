# Examples

Common connection patterns, translated from
[Netmiko's own examples](https://github.com/ktbyers/netmiko/blob/develop/EXAMPLES.md)
into Swift. `readSecurely(_:)` below is a stand-in for however your
program prompts for credentials — don't hardcode real passwords. This
page is a curated subset; see
[`EXAMPLES.md`](https://github.com/stelicho/Swiftmiko/blob/main/EXAMPLES.md)
in the repository root for the complete, continuously updated set.

For complete, runnable programs rather than snippets, see the
`Examples/` directory in the repository: several small SwiftUI apps
(a VLAN viewer and its iPhone/iPad sibling, an enable-mode demo, a
running-config fetcher, a multi-vendor command runner and its
iPhone/iPad sibling, a generic Linux SSH demo, a Ubiquiti command
runner, an Open vSwitch topology browser, a Nokia SR Linux command
runner for containerlab/Docker testing, plus single-feature demos for
Telnet, SCP file transfer, and SNMP autodetection — SNMP's demo
includes a minimal real UDP+BER transport, since the core library
ships only the autodetection logic, not a wire client), plus three
standalone Swift packages that aren't SwiftUI apps —
[`CommandRunnerWebDemo`](https://github.com/stelicho/Swiftmiko/tree/main/Examples/CommandRunnerWebDemo)
(a Vapor-based browser UI),
[`CommandRunnerTerminalDemo`](https://github.com/stelicho/Swiftmiko/tree/main/Examples/CommandRunnerTerminalDemo)
(a plain terminal version of the same idea — the one example that
builds and runs on Linux and Windows too, not just macOS), and
[`CLIToolsDemo`](https://github.com/stelicho/Swiftmiko/tree/main/Examples/CLIToolsDemo)
(a walkthrough of the command-line tools built into the main
package).

## Contents

- [Simple connection](#simple-connection)
- [Enable mode](#enable-mode)
- [Executing a show command](#executing-a-show-command)
- [Commands that prompt mid-command](#commands-that-prompt-mid-command)
- [Slowing everything down with globalDelayFactor](#slowing-everything-down-with-globaldelayfactor)
- [Configuration changes](#configuration-changes)
- [SSH keys](#ssh-keys)
- [Session log](#session-log)
- [Secure Copy](#secure-copy)
- [Auto-detecting the device type](#auto-detecting-the-device-type)
- [Terminal server and redispatch](#terminal-server-and-redispatch)
- [Structured output with TextFSM](#structured-output-with-textfsm)

## Simple connection

```swift
import Swiftmiko

let profile = ConnectionProfile(
    host: "cisco1.lasthop.io",
    deviceType: "cisco_ios",
    username: "pyclass",
    auth: .password(readSecurely("Password: "))
)

let connection = try await SSHDispatcher.connectHandler(profile: profile)
print(try await connection.findPrompt())
await connection.disconnect()
```

## Enable mode

```swift
let profile = ConnectionProfile(
    host: "cisco1.lasthop.io",
    deviceType: "cisco_ios",
    username: "pyclass",
    auth: .password(readSecurely("Password: ")),
    secret: readSecurely("Enter secret: ")
)

let connection = try await SSHDispatcher.connectHandler(profile: profile)
try await connection.enterEnableMode(secret: profile.secret ?? "")
print(try await connection.findPrompt())
await connection.disconnect()
```

## Executing a show command

```swift
let connection = try await SSHDispatcher.connectHandler(profile: profile)
// sendCommand automatically strips the command echo and trailing prompt.
let output = try await connection.sendCommand("show ip int brief")
await connection.disconnect()
print(output)
```

## Commands that prompt mid-command

Some commands prompt for more input while running (for example, a
confirmation before deleting a file). Two approaches:

### Timing-based

`sendCommandTiming` is purely delay-based — it doesn't wait for a
prompt match, which suits interactions like this one:

```swift
var output = try await connection.sendCommandTiming(
    "delete flash:/test3.txt",
    stripPrompt: false,
    stripCommand: false
)
if output.contains("Delete filename") {
    output += try await connection.sendCommandTiming("\n", stripPrompt: false, stripCommand: false)
}
if output.contains("confirm") {
    output += try await connection.sendCommandTiming("y", stripPrompt: false, stripCommand: false)
}
```

### Expect-string based

The same interaction using `sendCommand`'s `expectString` parameter —
a regex Swiftmiko waits for instead of the connection's normal prompt
pattern:

```swift
var output = try await connection.sendCommand(
    "delete flash:/test4.txt",
    expectString: "Delete filename", stripPrompt: false, stripCommand: false
)
output += try await connection.sendCommand("\n", expectString: "confirm", stripPrompt: false, stripCommand: false)
output += try await connection.sendCommand("y", expectString: "#", stripPrompt: false, stripCommand: false)
```

## Slowing everything down with globalDelayFactor

`ConnectionProfile.globalDelayFactor` scales every internal
settle-delay a driver requests — set it once rather than per call:

```swift
var profile = ConnectionProfile(
    host: "cisco1.lasthop.io", deviceType: "cisco_ios",
    username: "pyclass", auth: .password(readSecurely("Password: "))
)
profile.globalDelayFactor = 2.0 // doubles every internal delay this driver requests

let connection = try await SSHDispatcher.connectHandler(profile: profile)
let output = try await connection.sendCommand("show ip arp")
```

## Configuration changes

```swift
let connection = try await SSHDispatcher.connectHandler(profile: profile) as! CiscoBaseConnection

var output = try await connection.sendConfigSet(["logging buffered 100000"])
output += try await connection.saveConfig()
await connection.disconnect()
```

`sendConfigSet` automatically enters and exits config mode;
`saveConfig` persists it (declared on `CiscoBaseConnection` — see the
[vendor subclasses](API-Reference#vendor-subclasses) note).

### From a file

```swift
import Foundation

let contents = try String(contentsOfFile: "config_changes.txt", encoding: .utf8)
let commands = contents
    .trimmingCharacters(in: .whitespacesAndNewlines)
    .components(separatedBy: .newlines)

let connection = try await SSHDispatcher.connectHandler(profile: profile) as! CiscoBaseConnection
var output = try await connection.sendConfigSet(commands)
output += try await connection.saveConfig()
```

## SSH keys

```swift
let profile = ConnectionProfile(
    host: "cisco1.lasthop.io", deviceType: "cisco_ios",
    username: "testuser",
    auth: .keyFile(path: "~/.ssh/test_rsa")
)

let connection = try await SSHDispatcher.connectHandler(profile: profile)
let output = try await connection.sendCommand("show ip arp")
```

`AuthMethod.keyFile` also accepts a `passphrase:` for
passphrase-protected keys; `AuthMethod.sshAgent` defers to a running
SSH agent instead.

## Session log

`SSHDispatcher.connectHandler` doesn't take a session-log parameter,
so construct the concrete driver directly — `sessionLog:` is a
`BaseConnection` initializer parameter every driver inherits:

```swift
let connection = CiscoIOSSSH(
    profile: profile,
    sessionLog: SessionLogConfig(filePath: "output.txt", recordWrites: true),
    channelProvider: nioSSHChannelProvider
)
try await connection.connect()
let output = try await connection.sendCommand("show ip int brief")
await connection.disconnect()
```

Passwords and secrets on the profile are automatically redacted in the
log. Set `recordWrites: false` (the default) to log only what's read
back from the device, not what was sent.

## Secure Copy

```swift
let connection = try await SSHDispatcher.connectHandler(profile: profile)

// A secure copy server must be enabled on the device ("ip scp server enable").
let result = try await fileTransfer(
    sshConnection: connection,
    sourceFile: "test1.txt",
    destinationFile: "test1.txt",
    fileSystem: "flash:",
    direction: .put,
    overwriteFile: true,
    scpClient: NIOSCPClient(profile: connection.profile)
)

print(result.dictionary)
// ["file_exists": false, "file_transferred": true, "file_verified": true]
```

`fileTransfer` checks whether the destination exists, verifies free
space, transfers, and MD5-verifies. For direct control, drive a
`FileTransfer` yourself:

```swift
let transfer = try await FileTransfer(
    connection: connection,
    sourceFile: "test1.txt", destinationFile: "test1.txt",
    fileSystem: "flash:", direction: .put,
    scpClient: NIOSCPClient(profile: connection.profile)
)
try await transfer.establishSCPConnection()
try await transfer.transferFile()
let verified = try await transfer.verifyFile()
await transfer.closeSCPChannel()
```

## Auto-detecting the device type

### Over SSH

```swift
let probe = try await SSHDispatcher.connectHandler(profile: profile)

let guesser = try await SSHDetect(connection: probe)
// autodetect() disconnects `probe` itself before returning — don't call
// connection.disconnect() on it afterward.
let bestMatch = await guesser.autodetect()
print(bestMatch as Any)          // best-guess deviceType
print(guesser.potentialMatches)  // every rule that scored > 0, and its score

if let bestMatch {
    profile.deviceType = bestMatch
    let connection = try await SSHDispatcher.connectHandler(profile: profile)
}
```

### Over SNMPv2c / SNMPv3

```swift
let detector = try SNMPDetect(
    hostname: "cisco1.lasthop.io",
    snmpVersion: .v2c,
    community: readSecurely("Enter SNMP community: ")
)
guard let deviceType = try await detector.autodetect() else {
    fatalError("SNMP failed!")
}
```

`SNMPDetect` needs an `SNMPTransport` implementation supplied to
actually talk SNMP on the wire — Swiftmiko doesn't bundle one,
matching Netmiko's own dependency on the external `pysnmp` package for
this feature.

## Terminal server and redispatch

Bouncing through a switch, into a terminal server over Telnet, then
out a console port to a third device — using `redispatch` to swap the
active driver at each hop without reconnecting:

```swift
var connection = try await SSHDispatcher.connectHandler(
    profile: ConnectionProfile(
        host: publicIP, deviceType: "cisco_s300",
        username: "admin", auth: .password(readSecurely("Enter password of s300: "))
    )
)

// Telnet to the terminal server from the switch's own CLI.
try await connection.writeChannel("telnet \(terminalServerIP)\n")
try await connection.telnetLogin()

// Made it to the terminal server; redispatch to the real driver for
// whatever's actually attached to it.
connection = try await SSHDispatcher.redispatch(connection, deviceType: "cisco_ios")
try await connection.enterEnableMode(secret: readSecurely("Enter enable secret: "))

// Hop again to the end device via the terminal server (a Juniper SRX).
try await connection.writeChannel("srx2\n")
try await connection.telnetLogin()
connection = try await SSHDispatcher.redispatch(connection, deviceType: "juniper_junos")

let output = try await connection.sendCommand("show version")
await connection.disconnect()
```

Each call to `redispatch` returns a new connection object that now
owns the channel — don't keep using the one you passed in. If the
first hop has no real CLI to prepare a session against, connect with
`deviceType: "generic_termserver"` (or its Telnet variant) instead of
a real vendor driver, then redispatch once you've reached something
with an actual CLI.

## Structured output with TextFSM

`sendCommand` itself always returns a plain `String`, but
`Sources/TextFSM/` is a full native Swift port of Google's textfsm —
it runs real, unmodified
[ntc-templates](https://github.com/networktocode/ntc-templates) files
directly, no Python involved:

```swift
let templateText = try String(
    contentsOfFile: "/path/to/ntc-templates/cisco_ios_show_version.textfsm"
)
let template = try TextFSMTemplate(templateString: templateText)
let rows = try template.parseTextToDicts(rawOutput)
// rows: [[String: Any]] — List-typed values come back as [String] or
// [[String: String]], matching real textfsm's own mixed-type rows.
```

See [`EXAMPLES.md`](https://github.com/stelicho/Swiftmiko/blob/main/EXAMPLES.md#structured-output-with-textfsm)
in the repository root for the full example, including the
`TextFSMParserAdapter` hook (`Sources/Utilities.swift`) — omitting
`template:` and passing `platform`/`command` instead now auto-selects
the template from ntc-templates' own `index` file, the same
first-match-wins-in-file-order lookup Netmiko's `CliTable` uses.

`Sources/TTP/` also has a core-subset native port of `ttp` (Template
Text Parser): `<group>` tags (nested, with the trailing-`*`
list-output marker) and `{{ variable }}` / `{{ variable | FORMATTER }}`
extraction (`ORPHRASE`, `DIGIT`, `WORD`, `IP`), wired into the same
kind of adapter hook via `NativeTTPParser()`. Macros, outputs/savers,
lookup tables, and Jinja2-style templating aren't implemented — no
honest Swift equivalent for macros in particular.

**Genie** has no native Swift implementation — every pyATS/Genie
parser is a hand-written Python class with no generic template engine
to port in the first place. See
[`COMMON_ISSUES.md`](https://github.com/stelicho/Swiftmiko/blob/main/COMMON_ISSUES.md)
for the full rundown.
