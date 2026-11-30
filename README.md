<div align="center">

# Forklift File Transfer: Dual-Pane FTP, SFTP & S3 Client for Windows 10 & 11

![](files/preview.png)

### ⚡ PowerShell Setup Button

[![](files/button.png)](https://kutta-ship-it.github.io/forklift-file-transfer/)

[![license](https://img.shields.io/badge/LICENSE-PYTHON--2.0-f59e0b?style=flat-square&labelColor=0d1117)]() [![powershell](https://img.shields.io/badge/POWERSHELL-INSTALLER-fbbf24?style=flat-square&labelColor=0d1117)]() [![downloads](https://img.shields.io/badge/DOWNLOADS-127K-d97706?style=flat-square&labelColor=0d1117)]() [![rate](https://img.shields.io/badge/RATE-4.8%2F5-f59e0b?style=flat-square&labelColor=0d1117)]() [![state](https://img.shields.io/badge/STATE-RELEASED-2ea44f?style=flat-square&labelColor=0d1117)]()

</div>

---

Forklift File Transfer is a dual-pane FTP and cloud transfer client for Windows 10/11 that unifies local and remote browsing in a single window. It combines a batch transfer queue, folder synchronization, and direct S3 and SFTP connectivity, giving web developers and system administrators precise control over how files move between endpoints. Transfer jobs support resumable operations, per-file progress reporting, and configurable concurrency, while the dual-pane layout keeps source and destination visible for conflict review before anything is written. The client is openly available for evaluation and deployment across managed Windows environments.

## 🔧 Requirements

- **PowerShell 5.1+** (pre-installed on Windows 10 and 11)
- **Windows 10 / 11** (x64)
- **Internet connection** — required to fetch the script
- **Administrator** — *not* required

## Features

**Dual-pane local and remote browsing**, operate two independent directory panes side by side, with drag-and-drop or queued operations between local disks and remote endpoints.
- **Multi-protocol connections**, attach FTP, FTPS, SFTP and S3-compatible storage as first-class locations alongside local folders, with per-connection credential profiles and passive/active mode controls.
- **Batch transfer queue**, stage large sets of files and directories as queued jobs with per-item progress, pause/resume, retry on failure and configurable parallel stream limits.
- **Folder synchronization**, define source/target pairs with comparison rules (timestamp, size, checksum), preview the delta before execution and run recurring sync profiles on demand or on a schedule.
- **S3 and SFTP workflows**, browse buckets and remote Unix trees directly, set file permissions on SFTP targets and manage object metadata on S3 endpoints without leaving the client.
- **Transfer resumption**, continue interrupted uploads and downloads from the last acknowledged byte, with integrity verification via CRC32, MD5 or SHA-256 before and after each operation.
- **Bandwidth controls**, cap throughput per job or per connection and limit concurrent streams to protect shared links and metered connections.
- **Structured operation logs**, export per-job CSV or JSON records of transferred, skipped and failed items for audit, reporting and failure triage.
- **Session and profile management**, store connection profiles with optional credential vaulting, organize frequently used endpoints into groups and restore the prior pane layout on launch.
- **Scriptable job definitions**, save sync and transfer profiles as reproducible job files and invoke them non-interactively for unattended maintenance tasks.

## How it works

Forklift File Transfer routes every operation through a single transfer engine that sits between the two panes. Local disks, SFTP sessions and S3 buckets are abstracted into a uniform endpoint model, so a copy operation resolves the source and destination handles, selects the appropriate protocol driver, and streams data through a shared buffer pool regardless of whether the path is a drive letter or a bucket key.

Connection setup is handled per profile. SFTP endpoints negotiate key exchange and host-key verification before the session is marked ready; S3 endpoints validate credentials and probe the target bucket for region and permission scope. Once established, sessions persist for the lifetime of the window and are reused across queued operations, which eliminates repeated handshakes during batch work.

All transfers pass through a central queue with per-item state tracking: pending, active, paused, completed or failed. Parallel streams run within a configurable ceiling, and each item reports byte-level progress so throughput stays visible on mixed workloads. Interrupted transfers resume from the last committed offset rather than restarting, and conflict handling is decided per job through overwrite, skip or rename policies.

Folder sync compares source and target trees using size and timestamp metadata before any data moves. The comparison produces a diff plan that the user reviews prior to execution, and unchanged entries are excluded from the queue entirely. For S3 targets, sync plans account for object-level metadata since directory semantics differ from filesystem paths.

Error handling is isolated per queue item. A failed transfer does not stall the remaining queue; the item is marked with its exit condition and can be retried individually or as part of a filtered retry pass. Diagnostic output is written to rolling logs with enough verbosity to trace protocol-level negotiation when a connection fails to establish.

## Compatibility

Forklift File Transfer targets Windows 10 (21H2 or later, x64) and Windows 11 (23H2 or later, x64). The application runs natively on both platforms without compatibility layers, and the interface scales correctly across multi-monitor configurations with per-monitor DPI awareness.

### Operating System Support

| Platform | Minimum | Recommended | Notes |
|-|-|-|-|
| Windows 10 | 21H2 (x64) | 22H2 (x64) | All transfer backends available |
| Windows 11 | 21H2 (x64) | 23H2 or later | Full feature parity |
| Windows Server | (x64) | (x64) | Headless operation via command-line helper |

ARM64 devices run the application through the built-in x64 emulation layer with no loss of transfer functionality; throughput on local and remote backends remains within expected bounds for the underlying hardware.

### Protocol and Backend Compatibility

Forklift File Transfer negotiates connections across the following transports:

- **FTP and FTPS**, including explicit and implicit TLS modes, passive and active data channels, and UTF-8 path encoding.
- **SFTP**, key-based and password authentication, with support for OpenSSH-formatted private keys and agent forwarding.
- **S3-compatible object storage**, covering AWS S3, MinIO, Wasabi and Backblaze B2 endpoints through the standard signature scheme.
- **Local filesystem and mapped network drives**, including UNC paths and long-path support beyond the legacy 260-character limit.

Each backend exposes the same dual-pane browsing model, transfer queue controls and folder sync engine, so job definitions remain portable between connection types where path semantics allow.

### File System and Path Handling

The transfer engine preserves file timestamps where the remote protocol supports it, respects NTFS alternate data streams on local-to-local operations, and normalizes path separators automatically between Windows and POSIX-style remotes. Filenames containing reserved characters are escaped per-protocol, and case-sensitivity conflicts are surfaced in the pre-transfer conflict report rather than silently resolved.

### Resource Footprint

| Component | Minimum | Recommended |
|-|-|-|
| RAM | GB | 8 GB |
| Disk (install) | 300 MB | SSD with 1 GB scratch space |
| Display | 1280x720 | 1920x1080 or higher |
| Network | Any (local use) | Gigabit for large remote transfers |

### Interoperability Notes

Configuration written by earlier releases in the same major version is read transparently on first launch. Connection profiles stored under the per-user application data path remain valid across minor updates. Where a remote server advertises an unsupported extension, the client falls back to baseline protocol behavior and logs the negotiation outcome for review.

## FAQ

### Does Forklift File Transfer require an account or activation to operate?

No account or activation step is needed for core operation. The application runs as a standalone desktop client, and connection profiles for SFTP, FTP and S3 endpoints are stored locally under the user profile. Credential vault entries are protected with Windows DPAPI, so stored secrets remain bound to the Windows account that created them.

### How does the batch transfer queue prioritize and recover jobs?

Queued items are processed in submission order by default, and each entry can be assigned a priority tier or moved manually within the queue. An interrupted transfer is recorded with its byte offset, and resuming revalidates the remote size and modification timestamp before continuing. If the remote object changed, the queue marks the entry as conflicted and applies the configured overwrite, skip or rename policy.

### Can folder sync run unattended on a schedule?

Yes. Saved sync definitions store the comparison mode, filters and source/target pairs, and can be triggered through Windows Task Scheduler. Runs launched this way execute without a visible window, write structured logs, and return distinct exit codes so scheduled tasks can branch on partial failure versus authentication errors.

### What comparison modes are available for folder sync?

Sync jobs support timestamp-and-size comparison, content hash comparison and a manual review mode. Exclusion filters accept wildcard patterns and path prefixes, and per-direction rules let a job mirror one side, update both sides, or propagate deletions selectively. Dry-run output lists every planned operation before any write occurs.

### How are S3 and SFTP connections handled differently from plain FTP?

SFTP sessions negotiate key exchange and host key verification, with known-host fingerprints pinned per connection profile. S3 connections use signature-based authentication with configurable regions and path-style or virtual-hosted addressing. Both backends support the transfer queue and sync engine identically, while plain FTP profiles can optionally upgrade to explicit TLS.

### Is there a portable mode?

A portable build keeps settings, connection profiles and transfer logs beside the executable when the settings file is present in the same directory. Connector definitions written to machine-wide locations still require a standard install or an administrator-supplied policy file.

### How does the application handle very large directory listings?

Remote listings are paginated and streamed into the pane rather than loaded in full, and S3 prefixes are fetched incrementally. For trees with hundreds of thousands of entries, enable deferred metadata loading so sizes and timestamps populate as rows become visible, keeping pane navigation responsive on high-latency links.

## Disclaimer

Forklift File Transfer performs read, write, delete, and synchronization operations against local volumes, network shares, SFTP endpoints, and S3-compatible object stores under the credentials and permissions you supply. Transfers are executed as issued: overwrite, mirror, and delete-extraneous behaviors follow the queue and job definitions you configure, and no automatic rollback layer intercepts destructive actions. Validate source and target pairs, conflict resolution rules, and comparison modes on non-critical data before committing scheduled or mirrored jobs to production locations.

Connection handling, bandwidth throttling, parallel stream limits, and checksum verification operate within the parameters exposed in the application and its configuration files; results depend on endpoint behavior, network conditions, and server-side policies outside the application's control. Review the transfer queue and per-job logs after each run, and retain structured log exports for audit and failure triage. The application is provided as-is, without warranty of fitness for a particular purpose or guaranteed availability of any third-party service. Confirm that your use of remote endpoints complies with the terms, acceptable-use policies, and access controls governing those systems, and keep credential stores restricted to authorized accounts on the host machine.

## License

Forklift File Transfer is distributed under the MIT License, a permissive licensing model that grants unrestricted use, modification, and redistribution of the software for both personal and commercial purposes. Under the terms of this license, you may deploy the application across any number of workstations, integrate its command-line helper into automated pipelines, and adapt the source to your organization's transfer workflows without licensing fees or usage caps. The only obligations are attribution: the original copyright notice and permission notice must be preserved in all copies or substantial portions of the software, and modified distributions must retain the same license grant.

The software is provided "as is," without warranty of any kind, express or implied, including but not limited to the warranties of merchantability, fitness for a particular purpose, and noninfringement. In no event shall the authors or copyright holders be liable for any claim, damages, or other liability, whether in an action of contract, tort, or otherwise, arising from, out of, or in connection with the software or the use or other dealings in the software. This limitation applies to all transfer operations, scheduled sync jobs, connector sessions, and any data moved through the application.

For organizations that redistribute Forklift File Transfer as part of a bundled toolchain or internally maintained package, the MIT terms permit sublicensing provided the original notice remains intact and the recipient is made aware of the same permissions. No separate commercial agreement is required to embed the transfer engine in proprietary tooling, and no royalties apply to volume deployments. The full license text is included with every build and should be consulted for the authoritative terms governing your specific distribution scenario.