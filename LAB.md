# Does a second connection help?

Use a stable direct download with permission and a known SHA-256 digest. Budget for repeated mobile downloads. Disable phone Wi-Fi so tethering uses cellular data.

1. Run Wi-Fi alone, tethering alone, then both. Select the desired single adapter first in single mode.
2. Repeat three rounds, rotating the starting mode. Save each result under a fresh name.
3. In PowerShell run `Get-FileHash .\sample.bin -Algorithm SHA256` for each output. Compare with the publisher's digest. Record failures separately.
4. Copy the table for each round. Record actual transfer mode, including fallback.

| Requested | Actual mode | Seconds | Wi-Fi bytes | USB bytes | Hash matches |
|---|---|---:|---:|---:|---|
| Wi-Fi | | | | | |
| USB | | | | | |
| Both | | | | | |

Divide the faster single-link median time by the combined median time. Above 1 means faster completion. Report file size, failed attempts and all timings. A shared bottleneck or server limit can erase any gain.

## Follow-up experiment

Start on Wi-Fi and attach tethering midway. Record when USB first supplies bytes. Repeat with a smaller file. Can the second adapter join before workers claim the remaining ranges?

For a classroom report, share anonymized observations and the tested commit. Keep private URLs and network identifiers out of public issues.
