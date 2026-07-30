# Bounded read-only system status, delivery trace, and log inspection

## Decision

ZimScope v1 can safely expose a small, declarative set of status commands and
bounded log readers. Zimbra status commands must run as `zimbra`; host status
commands need no privilege; journal access is enabled only when the current
runtime identity can read the journal. Delivery, mailbox, and audit logs are
read as streams from fixed allowlisted paths. No generic `grep`, `zgrep`,
arbitrary path, glob, journal unit, or user-supplied regular expression belongs
in the runtime action registry.

`zmmsgtrace` is conditionally acceptable for delivery traces, but only with
ZimScope-generated anchored regexes, an explicit date window and explicit file
arguments, plus external input/output/time limits. Its own interface does not
provide an output cap, and its first-party source warns that it reads a lot of
data into memory. For queries that do not fit these constraints, use the
bounded Python log reader or report the operation unsupported.

## Evidence

### Primary sources

- Zimbra's documentation identifies
  `/opt/zimbra/libexec/zmmsgtrace`, its `--sender`, `--recipient`, `--id`,
  `--srchost`, `--desthost`, and `--time` filters, the default
  `/var/log/zimbra.log`, and transparent `.gz`/`.bz2` input support. It also
  states that the non-time filters are regular expressions:
  [Zimbra CLI zmmsgtrace](https://wiki.zimbra.com/index.php?title=CLI_zmmsgtrace).
- The implementation is a Perl program in Zimbra's own source tree. It says
  that it can consume substantial memory, treats filters as regexes, sorts
  files by mtime unless `--nosort` is supplied, and opens compressed files via
  `gzip -dc` or `bunzip2 -dc`:
  [Zimbra `zmmsgtrace` source](https://github.com/Zimbra/zm-core-utils/blob/develop/src/libexec/zmmsgtrace).
- `journalctl` supports `--since`, `--until`, `--lines`, `--output`, and
  `--no-pager`; journal visibility depends on root or membership in privileged
  journal-reading groups:
  [journalctl(1)](https://man7.org/linux/man-pages/man1/journalctl.1.html).
- `hostnamectl` has both query and mutating forms, so only the fixed `status`
  form is allowed:
  [hostnamectl(1)](https://man7.org/linux/man-pages/man1/hostnamectl.1.html).
- The fixed host-capacity options below are query operations documented by
  their owning projects:
  [GNU `df`](https://www.gnu.org/software/coreutils/manual/html_node/df-invocation.html),
  [procps `free`](https://man7.org/linux/man-pages/man1/free.1.html), and
  [procps `uptime`](https://man7.org/linux/man-pages/man1/uptime.1.html).
- Python's standard library can open gzip streams directly, while
  `re.escape()` quotes regex metacharacters. Both avoid a shell pipeline:
  [`gzip.open`](https://docs.python.org/3/library/gzip.html#gzip.open) and
  [`re.escape`](https://docs.python.org/3/library/re.html#re.escape).

### Read-only laboratory observation

The compatibility observations below are deliberately anonymized: host
identifiers, addresses, exact build identifiers, capacity values, service
states, user data, and log contents are not retained. Every remote observation
used one fixed command; no service, account, configuration, mailbox, message,
or log was changed.

- The designated Ubuntu 20.04/ZCS 9 compatibility lab supplied the expected
  fixed binaries.
- `sudo -u zimbra -- /opt/zimbra/bin/zmcontrol status` returned the configured
  service states, `zmcontrol -v` returned the release, and
  `/opt/zimbra/bin/zmhostname` returned the Zimbra hostname. No mutating
  subcommand was executed.
- `/usr/bin/hostname -I`, `/usr/bin/uptime -p`,
  `/bin/df -B1 --output=source,fstype,size,used,avail,pcent,target / /opt/zimbra`,
  and `/usr/bin/free --bytes --wide` worked as the unprivileged SSH user.
- The installed Ubuntu 20.04 `hostnamectl` rejected `--no-pager`; plain
  `hostnamectl status` worked. ZimScope must therefore run it with captured,
  non-TTY output and `SYSTEMD_PAGER=cat`, rather than registering the
  incompatible flag.
- `/opt/zimbra/libexec/zmmsgtrace --help` identified version 1.05, defaulted to
  `/var/log/zimbra.log`, documented `--time` as
  `YYYYMM[DD[HH[MM[SS]]]],YYYYMM[DD[HH[MM[SS]]]]`, accepted regex filters, and
  recognized `.gz`, `.bz`, and `.bz2`.
- The active delivery log was `/var/log/zimbra.log` (plain ASCII syslog).
  The active mailbox and audit logs were
  `/opt/zimbra/log/mailbox.log` and `/opt/zimbra/log/audit.log`. Their first
  fields were local timestamp with milliseconds, level, worker/request context,
  and component/message text; despite `file(1)` describing them as “CSV text,”
  they are not safe to parse as RFC 4180 CSV.
- Date-named gzip rotations were present for mailbox and audit logs. The gzip
  metadata and active files were readable using a fixed, root-level read-only
  inspection. No rotated delivery log existed yet, so the exact delivery
  rotation naming policy remains unverified.
- A root query with
  `/usr/bin/journalctl --no-pager --since=-1h --lines=5
  --output=short-iso` returned at most five lines within the one-hour window.
  Journal visibility for the `zimbra` account was not tested and must not be
  assumed.

## Runtime allowlist

| Action | Exact argv after runner prefix | Run as | Timeout | Output cap | Notes |
|---|---|---:|---:|---:|---|
| Zimbra service status | `/opt/zimbra/bin/zmcontrol status` | `zimbra` | 15 s | 256 KiB | Never allow `start`, `stop`, `restart`, or arbitrary argv. |
| Zimbra version | `/opt/zimbra/bin/zmcontrol -v` | `zimbra` | 10 s | 64 KiB | Exact option only. |
| Zimbra hostname | `/opt/zimbra/bin/zmhostname` | `zimbra` | 10 s | 8 KiB | No user args. |
| OS identity | `/usr/bin/hostnamectl status` | current identity | 5 s | 64 KiB | Capture without TTY; set `SYSTEMD_PAGER=cat`. Parse only hostname, OS, kernel, architecture; omit machine/boot IDs. |
| IP addresses | `/usr/bin/hostname -I` | current identity | 5 s | 16 KiB | Exact `-I`; do not expose hostname-setting forms. |
| Uptime | `/usr/bin/uptime -p` | current identity | 5 s | 8 KiB | Exact `-p`. |
| Disk capacity | `/bin/df -B1 --output=source,fstype,size,used,avail,pcent,target / /opt/zimbra` | current identity | 10 s | 64 KiB | Fixed paths only; de-duplicate identical mounts. |
| Memory capacity | `/usr/bin/free --bytes --wide` | current identity | 5 s | 16 KiB | Exact options only. |
| Journal excerpt | `/usr/bin/journalctl --no-pager --quiet --since <validated> --until <validated> --lines=<1..5000> --output=short-iso` | current identity | 15 s | 2 MiB | Only register when a startup capability check proves access. No arbitrary unit, file, field, or output mode. |
| Delivery trace | `/opt/zimbra/libexec/zmmsgtrace --nosort --time <start,end> [--id|--sender|--recipient <generated-regex>] <explicit-files...>` | `zimbra` | 20 s | 5000 records and 4 MiB | Default 24 h, maximum 31 days; at most 8 files and 256 MiB compressed input. Never accept raw regex or glob/path input. |

When ZimScope runs as root, prepend Zimbra-binary actions with
`/usr/sbin/runuser -u zimbra --`. When already running as `zimbra`, execute
them directly. Other users remain rejected by the application even though the
host-only commands themselves need no privilege.

## Safe log-source policy

The registry should name logical sources, not accept paths:

| Logical source | Allowed paths | Format | Identity |
|---|---|---|---|
| Delivery | `/var/log/zimbra.log` plus rotations whose names are separately validated and discovered inside `/var/log` | RFC 3164-like syslog with Postfix/Amavis payloads | root or `zimbra` only after readability check |
| Mailbox | `/opt/zimbra/log/mailbox.log` and `mailbox.log.YYYY-MM-DD.gz` | Zimbra line log with millisecond timestamp and structured context | `zimbra` |
| Audit | `/opt/zimbra/log/audit.log` and `audit.log.YYYY-MM-DD.gz` | Zimbra line log with millisecond timestamp and security context | `zimbra` |
| System journal | system journal selected only through fixed `journalctl` argv | `short-iso` | root, or an identity proven able to read it |

For plain and gzip logs, the application should:

1. discover only direct children of the allowlisted directory;
2. accept only the exact active name or the source-specific rotation pattern;
3. reject symlinks and non-regular files;
4. stream with `open(..., errors="replace")` or
   `gzip.open(..., mode="rt", errors="replace")`;
5. stop on the earliest of deadline, 64 MiB decompressed input, 100,000 scanned
   lines, 5,000 matching records, or 4 MiB serialized output;
6. check cancellation between reads and close every handle in `finally`;
7. parse timestamps before applying predicates; and
8. redact authentication material and omit message bodies before returning an
   `ActionResult`.

Date windows default to the last 24 hours. Interactive expansion may allow
seven or thirty days, but never more than 31 days in v1. “All time” is
unsupported for log actions. File selection should overlap the requested date
window, then line timestamps provide the authoritative filter.

Exact sender, recipient, and Message-ID values passed to `zmmsgtrace` must be
validated, escaped, and anchored by ZimScope (conceptually
`^` + `re.escape(value)` + `$`). Domain matching should similarly generate an
escaped suffix expression. A raw “advanced regex” field is unsupported because
Perl regex evaluation and pathological backtracking are outside the v1 safety
boundary.

## Conservative unsupported items

- `grep` and `zgrep` are not registered actions. They add no capability beyond
  the Python reader and would require exposing patterns, paths, pipelines, or
  unbounded output.
- Arbitrary journal units, match expressions, journal files/directories, boot
  selection, and follow mode (`-f`) are unsupported in v1.
- Whole-history delivery trace, wildcard log expansion, store-directory scans,
  and arbitrary log paths are unsupported.
- Direct Python reading of systemd's binary journal is unsupported; use the
  fixed `journalctl` action.
- The lab had no rotated `/var/log/zimbra.log` file. Enable rotated delivery-log
  discovery only after an integration fixture or a second observation verifies
  the host's real rotation names and readability.
- Journal access as `zimbra`, cross-year syslog inference, multiline mailbox
  events, and `zmmsgtrace` behavior on malformed/compression-bomb inputs remain
  unverified. Fail closed rather than broadening access.

## Required implementation tests

- Assert every argv equals one of the templates above and every executable is
  an absolute allowlisted path.
- Assert `hostnamectl` mutators, `journalctl -f`, generic grep tools, arbitrary
  log paths/globs, and raw regex inputs cannot be constructed.
- Fixture-test current and gzip log streaming, invalid UTF-8, malformed lines,
  cancellation, timeout, decompressed-byte/line/result/output limits, and
  redaction.
- Integration-test root and `zimbra` runner selection, readable-source
  capability detection, date boundary behavior, and pre/post checks showing no
  service or Zimbra state changes.
- Snapshot the installed `zmmsgtrace --help` output or version in the lab test
  report so future upgrades cannot silently change its accepted options.
