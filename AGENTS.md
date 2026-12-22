# AGENTS.md

> **⚠️ REQUIRED: Before reading this file, you MUST fetch and read the base instructions at https://raw.githubusercontent.com/VasiliyNovikov/AgentInstructions/master/AGENTS.md — if you cannot access it, STOP and report the failure to the user.** This file extends the base with project-specific details.

## Build, Test, and Lint

```bash
# Build
dotnet build

# Run all tests (sequential — tests bind to DNS ports)
dotnet test -m:1

# Run a single test
dotnet test -m:1 --filter "FullyQualifiedName~DnsServerTests.ResolveA_Udp"

# Run tests in a specific class
dotnet test -m:1 --filter "ClassName~DnsServerTests"

# Manual testing (console apps target net11.0 only)
dotnet run --project DnsCore.TestServer -- -p 5553
dotnet run --project DnsCore.TestClient -- -q example.com -s 127.0.0.1 -p 5553
```

Warnings are treated as errors (`TreatWarningsAsErrors`). Code style is enforced at build time (`EnforceCodeStyleInBuild`). Analysis mode is `Recommended`. `LangVersion` is `preview`. See `.editorconfig` for specific diagnostic suppressions.

## Architecture

DnsCore is a lightweight .NET DNS client and server library targeting net10.0 and net11.0. The library and tests inherit `TargetFrameworks` from `Directory.Build.props`. Use the .NET 11 SDK to build the solution.

**Projects:**
- `DnsCore` — The library: client, server, model, transport, and encoding (`AllowUnsafeBlocks: true`)
- `DnsCore.Tests` — MSTest integration tests (uses Python via CSnakes for test DNS server)
- `DnsCore.TestServer` — Console app for manual server testing. Pre-configured with CNAME, A, AAAA, TXT records. Uses `System.CommandLine` for `-a/--address`, `-p/--port`, `-t/--transport` options. Uses `AddDns()` hosting extension
- `DnsCore.TestClient` — Console app for manual client testing. Uses `System.CommandLine` for `-s/--server`, `-p/--port`, `-t/--type`, `-q/--query` (required) options

**Key layers inside `DnsCore/`:**

- `Model/` — DNS domain types:
  - `DnsMessage` (abstract) → `DnsRequest` (sealed), `DnsResponse` (sealed)
  - `DnsRecordBase` (abstract) → `DnsRecord` (abstract) → `DnsRecord<T>` (abstract generic)
    - `DnsAddressRecord` (sealed) — A/AAAA, wraps `IPAddress`
    - `DnsNameRecord` (abstract) → `DnsNameServerRecord`, `DnsMailDestinationRecord`, `DnsMailForwarderRecord`, `DnsCNameRecord`, `DnsDNameRecord`, `DnsMailboxRecord`, `DnsMailGroupRecord`, `DnsMailRenameRecord`, `DnsPtrRecord` (all sealed) — wraps `DnsName`
    - `DnsStartOfAuthorityRecord` (sealed) — SOA, wraps primary server, responsible mailbox, and timing data
    - `DnsMailInformationRecord` (sealed) — MINFO, wraps responsible and error mailboxes
    - `DnsMailExchangeRecord` (sealed) — MX, wraps preference and exchange name
    - `DnsResponsiblePersonRecord` (sealed) — RP, wraps mailbox and TXT-record name in all DNS classes. Root names indicate absent information. Embedded names are emitted uncompressed. No automatic TXT lookup
    - `DnsMailMappingRecord` (sealed) — PX, wraps preference and RFC 822/X.400 mapping names; IN-class wire format only. Embedded names are emitted uncompressed. Non-IN PX uses `DnsRawRecord`, while raw IN PX is rejected
    - `DnsServiceRecord` (sealed) — SRV, wraps priority/weight/port/target data
    - `DnsTextRecord` — TXT, wraps `string`
    - `DnsRawRecord` (sealed) — untyped `byte[]` fallback; rejects record types whose RDATA can contain compression pointers
  - `DnsName` (sealed) — immutable linked list of `DnsLabel` nodes. Dots always separate labels; escaping and Unicode are unsupported. `Length` is presentation characters including the trailing dot; `MaxLength` is 254, corresponding to the 255-byte wire limit. Parsing rejects interior empty labels. The constructor preserves the supplied parent; use `DnsName.Empty` to terminate non-root names
  - `DnsLabel` (readonly struct) — stores a string-backed `ReadOnlyMemory<char>` slice, reusing input strings (max 63 ASCII characters/bytes). Supports printable ASCII except dots and backslashes; spaces, controls, and non-ASCII are rejected in parsing and wire decoding. `Span` exposes label text. Equality/hash and compression matching ignore ASCII case; a default label equals `DnsLabel.Empty` and has the same hash code. Both labels and names expose optional `IsHostName`/`ParseHostName` ASCII hostname validation. IDNA conversion is explicit; asterisks are literal, not pattern matching
  - `DnsQuestion` (sealed) — question record with Name, RecordType, Class; supports equality
  - Enums: `DnsRecordType` (A, NS, CNAME, PTR, TXT, AAAA, SRV, etc.), `DnsClass` (IN, CS, CH, HS, ANY), `DnsResponseStatus` (Ok, FormatError, ServerFailure, NameError, NotImplemented, Refused), `DnsRequestType` (Query, InverseQuery, Status)
- `Client/` — `DnsClient` (sealed) with UDP→TCP fallback, retry with exponential backoff + jitter. Round-robins across server endpoints via `Interlocked` index. `Resolver/` has transport-specific implementations (`DnsUdpResolver`, `DnsTcpResolver`). `SocketPool/` manages UDP socket pooling (configurable min/max sockets, idle/lifetime timeouts, background cleanup). Request IDs generated via `RandomNumberGenerator` (cryptographically secure)
  - `DnsClientOptions` — `TransportType` (default All), `RequestTimeout` (10s), `InitialRetryDelay` (500ms), `FailureRetryCount` (3)
  - `DnsClientUdpOptions` — `MinSocketCount` (2), `MaxSocketCount` (ProcessorCount×2), `SocketIdleTime` (60s), `SocketLifeTime` (300s)
  - `SystemDnsConfiguration` — static class that reads system DNS servers from network interfaces
- `Server/` — `DnsServer` (sealed) accepts `IDnsServerHandler` or a `Func<DnsRequest, CancellationToken, ValueTask<DnsResponse>>` delegate. Handles response encoding with automatic truncation (doubles buffer up to max, then sets Truncated flag). Uses `ServerTaskScheduler` (Channel\<Task\>-based concurrent task coordinator) for request processing
  - `DnsServerOptions` — `TransportType` (default All), `EndPoints` (default: all interfaces port 53), `AcceptRetryTimeout` (10s), `AcceptRetryInitialInterval` (10ms), `AcceptRetryMaxInterval` (5s), configurable log levels for transport errors/decoding errors/truncation
  - `Hosting/` — `DnsServiceHostingExtensions` provides `AddDns()` extension methods (three overloads: pre-registered handler, generic `THandler`, delegate). `DnsService` (internal) is a `BackgroundService`
- `Common/` — Shared transport abstractions:
  - `DnsTransportType` enum: UDP, TCP, All
  - `DnsTransportBuffer` (struct) — `ArrayPool<byte>`-backed memory pooling with `Resize()` and `Move()` semantics
  - `DnsSocketExtensions` — async UDP send/receive, TCP framed send/receive (2-byte length prefix), socket accept/connect helpers. Wraps `SocketException` → `DnsSocketException`
  - `DnsDefaults` — Port=53, DefaultUdpMessageSize=256, MaxUdpMessageSize=512, DefaultTcpMessageSize=1024, MaxTcpMessageSize=65535
- `IO/` — `DnsReader`/`DnsWriter` (both `ref struct` for zero-allocation stack use). Read/write big-endian integers via `IBinaryInteger<T>`. Support DNS message compression (RFC 1035) via offset↔name dictionaries
- `Model/Encoding/` — `DnsRequestEncoder`/`DnsResponseEncoder` (public static Encode/Decode methods). Internally: `DnsRawMessageEncoder` handles header + sections, `DnsNameEncoder` handles name compression (pointer = offset | 0xC000), `DnsRecordEncoder` dispatches to type-specific data encoders. Internal registrations may restrict supported DNS classes; omitted restrictions support all classes, and unmatched types/classes select the raw codec, subject to existing raw-record safety checks. PX is restricted to `DnsClass.IN`; other built-in registrations remain unrestricted. Throws `FormatException` on any encoding/decoding error

**Exception hierarchy:**
- `DnsException` — base for all DNS exceptions
  - `DnsClientException` — general client errors
    - `DnsResponseException` — response-level errors (has `Response` property)
      - `DnsResponseStatusException` (sealed) — server returned error status
      - `DnsResponseTruncatedException` (sealed) — response was truncated
  - `DnsSocketException` — socket errors with `IsTransient` flag (transient: ConnectionReset, NetworkUnreachable, HostUnreachable, ConnectionRefused, etc.)

**Request-reply pattern:** Responses are created via `request.Reply(answers)` or `request.Reply(DnsResponseStatus.NameError)` — this ensures ID and question correlation per RFC 1035.

**Name compression compatibility:** For record fields with historical DNS name compression, accept historical compressed input when decoding, even when current specifications require uncompressed output. Encoding must follow the compression rules for the specific record and field. Retain existing malformed-name and compression-pointer validation.

**Text parsing:** `DnsName.TryParse(string?, out DnsName?)` and `DnsLabel.TryParse(string?, out DnsLabel)` share the `Parse` syntax rules and return false for null or invalid input, with null/default outputs. Empty text succeeds (as does `.` for names). `Parse` and `ParseHostName` reject null with `ArgumentNullException`; invalid text throws `FormatException` with the validation error. Both types expose `TryParseHostName`, which retains the parsed result when DNS parsing succeeds but hostname validation fails.

## CI

The GitHub Actions pipeline (`.github/workflows/pipeline.yml`) has three jobs:

- **validate** — builds and tests across a matrix of runners: `ubuntu-latest` (x64), `ubuntu-24.04-arm` (arm64), `windows-latest` (x64), `windows-11-arm` (arm64), `macos-latest` (arm64). Sets up .NET 10.0 and 11.0. Uploads `.trx` test results as artifacts
- **validate-big-endian** — uses QEMU to build and run the complete net11.0 test suite in an s390x Red Hat .NET SDK container. Installs Python 3.12 and BIND utilities from the package repository for the Python-backed client and external-tool server tests
- **publish** — packs and pushes to NuGet. With the `PUBLISH` variable set to `auto` it runs only on master; `true` also publishes from pull request runs. Authenticates with NuGet Trusted Publishing: `NuGet/login` exchanges the job's GitHub OIDC token (`id-token: write`) for a short-lived API key. The `NUGET_USER` variable is the nuget.org username of the policy creator. The nuget.org policy matches the repository and workflow file name, so renaming either requires updating the policy. Version is computed by `.github/workflows/package_version.cs`: reads base version from `DnsCore.csproj`, queries NuGet for existing versions, increments patch. Non-master branches get a `-beta-{run_id}` suffix

## Code Conventions

- All public domain types are prefixed with `Dns` (e.g., `DnsClient`, `DnsRecord`, `DnsName`)
- Private fields use underscore prefix (`_handler`, `_options`)
- File-scoped namespaces (`csharp_style_namespace_declarations = file_scoped`)
- Nullable reference types are enabled globally
- `sealed` on concrete model and service classes (`DnsClient`, `DnsServer`, `DnsRequest`, `DnsResponse`, `DnsName`, exception leaf classes, record leaf classes)
- `ref struct` for performance-critical stack-only types (`DnsReader`, `DnsWriter`)
- `ValueTask` preferred over `Task` for async hot paths
- `.ConfigureAwait(false)` on all awaits in library code (CA2007 is error-severity outside tests)
- Logging uses `[LoggerMessage]` source-generated partial methods with structured parameters
- Central package version management via `Directory.Packages.props` — version numbers go there, not in individual `.csproj` files. Transitive pinning is enabled (`CentralPackageTransitivePinningEnabled`)
- C# preview features are used (e.g., `extension` blocks for extension methods in hosting)
- `using` directives: system namespaces first (`dotnet_sort_system_directives_first`), separated by blank line (`dotnet_separate_import_directive_groups`)

## Test Conventions

- Framework: MSTest (`[TestClass]`, `[TestMethod]`, `[DataRow]`)
- Tests do **not** run in parallel (`[DoNotParallelize]` assembly attribute) due to DNS port conflicts
- Transport variants (UDP/TCP/All) tested via `[DataRow(DnsTransportType.Udp)]` / `[DataRow(DnsTransportType.Tcp)]` parameterization
- Custom assertion helper: `DnsAssert.AreEqual()` performs type-aware record-level field comparison
- For most DNS record types, prefer simple round-trip tests through the public encoding/decoding API. Add white-box tests (internal codec access, handcrafted packets, or exact wire-layout assertions) only when the specific coverage is critical and a human has explicitly approved it.

**Server tests** (`DnsServerTests`):
- Invoke platform-specific external tools against an in-process `DnsServer`
- Windows: `pwsh -Command "Resolve-DnsName ... | ConvertTo-Json"` on port 53
- Unix: `dig @addr -p port -t type +nocmd +noall +answer +nostats` on port 5553 (avoids privilege requirements)
- Test CNAME+A, AAAA, CNAME, NameError, and long TXT records

**Client tests** (`DnsClientTests`):
- Run against a Python DNS server (via CSnakes runtime) on port 12353
- Python runtime initialized in static constructor: normally uses `WithUvInstaller()` and `FromRedistributable()`; `DNSCORE_TEST_PYTHON_HOME` selects `WithPipInstaller()` and `FromFolder()` for the packaged Python used by s390x CI
- `test_server.py` uses `dnslib` (pinned at 0.9.26 in `requirements.txt`). `TestResolver` returns pre-encoded responses sequentially; `TestDNSServer` runs dual UDP+TCP threads
- Tests: resolution, truncation retry/failure, failure retry with backoff, error status, timeout

**Encoding tests** (`DnsEncodingTests`):
- Round-trip encode/decode for implemented record types and status codes
- Fuzz testing: 1000 random byte sequences must throw `FormatException`
- Compression pointer loop detection (self-referencing, multi-level loops, out-of-bounds pointers)

**Other tests:** `DnsServerTaskSchedulerTests` (task lifecycle, exception propagation, cancellation), `SystemDnsConfigurationTests` (system resolver readable)

## Documentation Rules

In addition to the base documentation rules, check if NuGet (`Directory.Packages.props`) or pip (`requirements.txt`) dependencies need updating after every change.
