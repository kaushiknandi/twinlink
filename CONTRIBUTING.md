# Working on TwinLink

On Windows 10 or 11 with .NET Framework 4.8, open Command Prompt in the repository root.

```bat
build.cmd
tests\run.cmd
tests\run.cmd --benchmark
```

The last command is optional. Loopback tests exercise transfer logic without a phone. Real adapter selection needs a separate hardware check.

Start in `src/Transfer.cs` for scheduling, `src/HttpTransport.cs` for HTTP transport and `src/CurlRequest.cs` for curl fallback. Add regression cases in `tests/TransferTests.cs`.

## Reporting a problem

Include Windows version, adapter types, selected mode, expected behavior and the first unexpected event. Review Copy details before posting. Remove addresses, private hostnames, credentials and signed links. A local reproduction is especially useful.

## Sending a change

Keep each pull request focused. Explain the failure or use case, list commands run and identify hardware checks still outstanding. For transfer changes, compare output bytes and exercise cancellation. For UI changes, include a redacted screenshot.

## Planned IPv6 work

1. Separate adapter selection from address-family selection. Keep existing IPv4 behavior covered.
2. Match source and destination families across DNS resolution, redirects and curl fallback. Report unavailable routes clearly.
3. Add IPv6 loopback tests for range integrity and cancellation. Explicitly report skipped cases on machines without IPv6.
4. Check IPv4-only, IPv6-only and dual-stack networks on Windows, including late tether attachment and link loss. Verify final hashes before documenting support.
