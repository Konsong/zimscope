# Rotated-log discovery and journal privilege capabilities

## Decision

ZimScope v1 should enable exactly three file-log families:

1. `/var/log/zimbra.log` and `/var/log/zimbra.log.1.gz` through
   `/var/log/zimbra.log.4.gz`;
2. `/opt/zimbra/log/mailbox.log`, plus date-suffixed
   `mailbox.log.YYYY-MM-DD` and `mailbox.log.YYYY-MM-DD.gz`; and
3. `/opt/zimbra/log/audit.log`, plus date-suffixed
   `audit.log.YYYY-MM-DD` and `audit.log.YYYY-MM-DD.gz`.

These are internal filename matchers over direct children of fixed directories,
not user paths or shell globs. Root and `zimbra` could read every member that
existed during the observation. Future unreadable members are skipped with a
capability warning; the application never elevates or changes permissions.

The fixed system journal action is enabled in root mode only. The lab's
`zimbra` account cannot open the journal for `zimbra.service`,
`rsyslog.service`, or `systemd-journald.service`; it is not in `adm` or
`systemd-journal`, and both bounded probes exited nonzero with an insufficient
permission error. ZimScope must show journal inspection as unavailable in
`zimbra` mode rather than invoking `sudo`.

Yearless delivery syslog entries are parsed by a bounded Python reader using
candidate-year disambiguation. `zmmsgtrace` applies one year to every parsed
log timestamp, so it is enabled only for same-calendar-year windows with an
explicit `--year`; cross-year delivery traces use the Python reader.

## Primary evidence

- Zimbra's first-party delivery rotation policy specifies a daily
  `/var/log/zimbra.log`, compression, and no `delaycompress`:
  [pinned `zmlogrotate`](https://github.com/Zimbra/zm-core-utils/blob/42911724f4f4355f23203285f4859fca9fe06286/conf/zmlogrotate).
  The installed Ubuntu policy inherited `rotate 4` and numeric suffixes from
  `/etc/logrotate.conf`. Logrotate documents inheritance, rotation counts,
  compression, and suffix handling in
  [logrotate(8)](https://man7.org/linux/man-pages/man8/logrotate.8.html).
- Zimbra's mailbox configuration names the active mailbox/audit files and
  date-based rollover patterns:
  [pinned Zimbra `log4j.properties`](https://github.com/Zimbra/zm-mailbox/blob/1f4a397d89fc873bd231ba116ad3cb6e28b70bf7/store-conf/conf/log4j.properties).
  The installed configuration used a one-day time policy. Both plain
  date-suffixed and gzip date-suffixed archives existed, so both forms must be
  recognized.
- RFC 3164's timestamp syntax is `Mmm dd hh:mm:ss`; it contains no year or
  timezone:
  [RFC 3164 section 4.1.2](https://datatracker.ietf.org/doc/html/rfc3164#section-4.1.2).
- Zimbra's parser explicitly notes that the log timestamp has no year,
  defaults one global year to the current year, and converts every message
  arrival using that same value:
  [pinned `zmmsgtrace` time handling](https://github.com/Zimbra/zm-core-utils/blob/42911724f4f4355f23203285f4859fca9fe06286/src/libexec/zmmsgtrace#L180-L255).
- `journalctl` documents time bounds, unit filters, line limits, and the
  journal-reading groups:
  [journalctl(1)](https://man7.org/linux/man-pages/man1/journalctl.1.html).

## Anonymized read-only lab observation

The observation used only fixed read commands on the designated Ubuntu
20.04/ZCS 9 compatibility host. Host identifiers, addresses, journal content,
log content, capacity values, and credentials are not retained. No rotation
was invoked; the daily rotation occurred naturally while the observation was
in progress.

Observed files and access:

| File form | Example state | Owner/mode observed | Root | `zimbra` |
|---|---|---|---:|---:|
| `/var/log/zimbra.log` | active plain text | `syslog:adm`, `0644` | read | read |
| `/var/log/zimbra.log.1.gz` | first numeric gzip rotation | `syslog:adm`, `0644` | read | read |
| `/opt/zimbra/log/mailbox.log` | active plain text | `zimbra:zimbra`, `0640` | read | read |
| `/opt/zimbra/log/mailbox.log.YYYY-MM-DD` | current date rotation | `zimbra:zimbra`, `0640` | read | read |
| `/opt/zimbra/log/mailbox.log.YYYY-MM-DD.gz` | older date rotation | `zimbra:zimbra`, `0664` | read | read |
| `/opt/zimbra/log/audit.log` | active plain text | `zimbra:zimbra`, `0640` | read | read |
| `/opt/zimbra/log/audit.log.YYYY-MM-DD.gz` | older date rotation | `zimbra:zimbra`, `0664` | read | read |

The configured delivery sequence is active plus `.1.gz` through `.4.gz`.
Only `.1.gz` had been produced at observation time; `.2.gz` through `.4.gz`
are allowed by the installed policy but not yet empirically populated. An
uncompressed numeric delivery rotation was neither configured nor observed.

The three relevant systemd units were installed. A root `journalctl` query
with fixed units, a 24-hour start, three-line cap, `short-iso`, and no pager
returned successfully. The equivalent bounded queries as `zimbra` exited 1
before returning entries. The account belonged only to its primary group and
`tty`, not a journal-reading group.

The server's configured timezone was `Europe/Istanbul`. This matters only at
the parser boundary; paths and filename dates remain literal local-server
dates.

## Fixed discovery algorithm

The application registry exposes a logical source enum (`delivery`, `mailbox`,
or `audit`), never a path. The source maps to one fixed directory and these
internal full-match rules:

| Source | Active name | Archive rule |
|---|---|---|
| Delivery | `zimbra.log` | `zimbra.log.` + one integer in `1..4` + `.gz` |
| Mailbox | `mailbox.log` | `mailbox.log.` + valid ISO calendar date + optional `.gz` |
| Audit | `audit.log` | `audit.log.` + valid ISO calendar date + optional `.gz` |

Discovery must:

1. use `os.scandir()` on only `/var/log` or `/opt/zimbra/log`;
2. inspect direct children only and never recurse;
3. require `entry.is_file(follow_symlinks=False)`;
4. full-match the internal rule and parse every date with
   `datetime.date.fromisoformat()` rather than trusting digit shape;
5. open read-only with `O_NOFOLLOW` where available, then `fstat()` and require
   a regular file;
6. select delivery active plus numeric archives in rank order, or mailbox/audit
   active plus only dates overlapping the validated query window;
7. re-check readability at open time, skipping a vanished/unreadable rotation
   with a structured warning; and
8. reject every other child, including extra numeric generations, `.bz2`,
   double suffixes, partial files, symlinks, devices, and user-provided names.

For a maximum 31-day request, mailbox/audit discovery examines at most the
active file and 32 date names per source. Delivery examines at most five files.
A rotation race may temporarily expose an unsupported name; fail closed and
allow the next refresh to discover the final supported name.

## Explicit-year and cross-year algorithm

All date inputs are validated and converted to the server's local calendar
before file selection. The end is inclusive, the start may not exceed it, and
the interval may not exceed 31 days.

Mailbox and audit lines already contain a four-digit year. Parse it strictly
and accept the line only when its timestamp falls inside the requested local
window.

For each RFC 3164 delivery timestamp:

1. parse only the English month token, day, and `HH:MM:SS`; reject malformed
   values and invalid leap dates;
2. enumerate each calendar year from `start.year` through `end.year` (at most
   two years under the 31-day cap);
3. construct the local wall-clock candidate for each enumerated year;
4. retain candidates inside the inclusive requested window;
5. accept the entry only when exactly one candidate remains;
6. skip it when none remains; if more than one remains, return an ambiguity
   error instead of guessing; and
7. normalize accepted records to an explicit-year timestamp before sorting and
   queue/message correlation.

This maps December entries to the start year and January entries to the end
year in a New Year window without trusting file mtime or numeric rotation
rank. A server timezone with a repeated DST wall-clock instant needs an
offset-aware parser; if the implementation cannot uniquely resolve that
instant, it must report the range unsupported. The observed lab timezone does
not introduce a repeated DST hour in supported dates.

For `zmmsgtrace`, require `start.year == end.year` and pass both
`--year YYYY` and a fully qualified `--time
YYYYMMDDHHMMSS,YYYYMMDDHHMMSS`. Never use it for a cross-year window. Pass
only the files returned by discovery as separate argv elements; never pass a
glob. Before calling it, stream-preflight gzip members under the same
decompressed-byte deadline. If preflight cannot finish within the caps, use
the Python reader or return a bounded-result notice.

## Capability matrix

| Capability | Root mode | `zimbra` mode | Other users |
|---|---|---|---|
| Active delivery log | enabled after open check | enabled after open check | runtime rejected |
| Numeric gzip delivery rotations `1..4` | enabled when present/readable | enabled when present/readable | runtime rejected |
| Active/date/date-gzip mailbox logs | enabled after open check | enabled after open check | runtime rejected |
| Active/date/date-gzip audit logs | enabled after open check | enabled after open check | runtime rejected |
| Fixed journal units | enabled after probe | disabled: observed permission denial | runtime rejected |
| Same-year `zmmsgtrace` | run as `zimbra` via `runuser` | direct | runtime rejected |
| Cross-year delivery trace | bounded Python reader | bounded Python reader | runtime rejected |

Root journal argv:

```text
/usr/bin/journalctl --no-pager --quiet
  --since <validated-local-ISO>
  --until <validated-local-ISO>
  --lines=<1..5000>
  --output=short-iso
  --unit=<one fixed unit>
```

The only fixed unit values are `zimbra.service`, `rsyslog.service`, and
`systemd-journald.service`. Startup capability probing uses the same template
with a one-minute window, one line, a five-second timeout, and 16 KiB combined
stdout/stderr cap. A nonzero result disables the action for that identity.
ZimScope does not alter groups, ACLs, journal configuration, or sudo policy.

## Exact bounded defaults

| Reader | Default/max range | Files | Scan/input cap | Result/output cap | Timeout |
|---|---:|---:|---:|---:|---:|
| Python delivery | 24 h / 31 d | 5 | 100,000 lines and 64 MiB decompressed | 5,000 records and 4 MiB | 20 s |
| Python mailbox or audit | 24 h / 31 d | 33 per source | 100,000 lines and 64 MiB decompressed | 5,000 records and 4 MiB | 20 s |
| Root journal | 24 h / 7 d | one of 3 fixed units per action | `--lines=500` default, 5,000 maximum | 2 MiB | 15 s |
| Same-year `zmmsgtrace` | 24 h / 31 d | 5 explicit files | 64 MiB aggregate on disk plus 64 MiB decompression preflight | 5,000 records and 4 MiB | 20 s |

The earliest limit wins. Cancellation is checked between streamed reads;
subprocess cancellation sends terminate, waits briefly, then kills and reaps
the child. “All time,” follow mode, retry with broader permissions, and
automatic range expansion do not exist.

## Fail-closed and pending cases

- Delivery generations beyond `.4.gz` are rejected even if a future host
  contains them; a reviewed registry/config update is required.
- Plain numeric delivery archives, date-suffixed delivery archives, and
  delivery `.bz`/`.bz2` were not configured or observed and are rejected.
- The component that converts older mailbox/audit date archives to gzip was
  not identified. Both empirically observed plain-date and date-gzip forms are
  safe to read; no compression action belongs to ZimScope.
- Audit plain-date rotation was not present during the observation. It is
  allowed because the same installed rolling policy names it and gzip
  conversion is not atomic from a reader's perspective; unreadable/absent
  files are simply skipped.
- `zimbra` journal inspection stays disabled. No installation step should add
  it to `adm`/`systemd-journal` or grant sudo merely to satisfy this feature.
- Yearless entries outside the validated window, ambiguous year candidates,
  ambiguous DST instants, malformed gzip, excessive decompression, and files
  changed during reading return bounded partial/error states rather than
  guessed data.

## Required tests

- Fixture-test every accepted and rejected filename, invalid calendar dates,
  symlink replacement, rotate-during-open, permission denial, corrupt gzip,
  and decompression limits.
- Unit-test Dec/Jan windows, leap day, no-candidate/multiple-candidate behavior,
  same-year `zmmsgtrace --year`, and cross-year `zmmsgtrace` rejection.
- Integration-test the capability matrix as root and `zimbra`, including exact
  nonzero journal denial in `zimbra` mode and no sudo fallback.
- Pre/post state tests must confirm discovery, gzip streaming, journal reads,
  and delivery parsing do not change service state, file metadata, mailbox
  state, or message flags.
