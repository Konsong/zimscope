# ZimScope v1 TUI and offline packaging decision

## Decision

Use **CPython with the standard-library `curses` module** for the ZimScope v1
full-screen UI.

- The production interpreter is `/usr/bin/python3`; the certified v1 deployment
  baseline is the laboratory host's Ubuntu-provided **CPython 3.8.10**. Keep the
  source language level at Python 3.8 (`requires-python = ">=3.8"`), but do not
  claim another production Python version until its UI/PTY suite has run there.
- The production runtime has **no third-party Python dependency**. `curses`,
  `curses.panel`, `curses.textpad`, `argparse`, `csv`, `gzip`, `json`,
  `subprocess`, and the other required facilities come from the Python standard
  library. Python documents `curses` as its Unix interface to ncurses and as the
  standard mechanism for portable advanced character-cell terminal handling
  ([Python `curses` documentation](https://docs.python.org/3.8/library/curses.html)).
- Build the application as an executable `zimscope.pyz` with a
  `#!/usr/bin/python3` shebang. Python's `zipapp` format requires a root
  `__main__.py`, supports an executable POSIX shebang, and has been in the
  standard library since Python 3.5
  ([Python `zipapp` documentation](https://docs.python.org/3.8/library/zipapp.html)).
- Ship the `.pyz` inside a versioned offline tar archive together with
  `install.sh`, `uninstall.sh`, `config/zimscope.example.toml`, documentation,
  license, and `SHA256SUMS`. Installation must copy files to `/opt/zimscope`,
  create `/usr/local/bin/zimscope`, and never invoke pip or a network client on
  the Zimbra host.
- Keep Bash limited to the installer, uninstaller, launcher, and packaging
  helpers. It must not implement the application, query composition, command
  registry, parsing, or TUI state.

This choice prioritizes the non-negotiable deployment and security constraints:
it runs on the host as found, has no application dependency resolver or package
download at install time, presents the same Python service boundary to both
`root` and `zimbra`, and does not tempt production code into shell pipelines.

## Laboratory evidence

On 2026-07-30, one scoped, read-only SSH command queried the supplied laboratory
host. It made no filesystem, package, configuration, account, mailbox, or
service change. The relevant output was:

```text
Linux 5.4.0-216-generic x86_64
Ubuntu 20.04
/usr/bin/python3
Python 3.8.10
3.8.10
curses.ncurses_version(major=6, minor=2, patch=20200212)
/usr/bin/whiptail
```

The checks were `uname`, `/etc/os-release`, `command -v`, `python3 --version`,
and a Python import/read of `curses.ncurses_version`. `command -v dialog`
returned no path. The credential was supplied only to the SSH prompt and was
not placed in a command, environment variable, file, issue, or output.

The result establishes that Python, its curses extension, ncurses, and whiptail
are available now; `dialog` would require an additional offline OS package.
Ubuntu's focal manpage identifies the installed whiptail line as newt
0.52.21-4ubuntu2 and documents its shell dialog-box widget set
([Ubuntu focal `whiptail(1)`](https://manpages.ubuntu.com/manpages/focal/man1/whiptail.1.html)).

There is one lifecycle caveat: upstream CPython 3.8 reached end of life on
2024-10-07
([Python version status](https://devguide.python.org/versions/)), and Ubuntu
20.04 left standard support in May 2025. Canonical lists Ubuntu 20.04 ESM
coverage through April 2030
([Ubuntu release cycle](https://ubuntu.com/about/release-cycle)).
Therefore the deployment prerequisite should explicitly require a maintained
Ubuntu Pro/ESM host or a supported OS upgrade. Bundling an unmaintained private
Python into ZimScope would not improve this security posture.

## Candidate comparison

| Candidate | Ubuntu 20.04 / offline fit | Tables, paging, forms, resize and keys | Testability and maintenance | Production-security consequence | Decision |
|---|---|---|---|---|---|
| Bash + `whiptail` | Already installed; no packaging work | Menus, input boxes, text boxes and gauges exist, but there is no stateful data-table abstraction; pagination, resize recovery, and long-result navigation become shell glue | Process-level tests are possible, but complex UI state, typed domain data, parsers, cancellation, and concurrency become difficult to isolate | Encourages command-string/pipeline composition in the same language as the UI; this is an avoidable risk for a strict argv-only registry | Reject as application stack; retain shell for small install helpers |
| Bash + `dialog` | Not installed in the lab, so an OS package and dependency must be carried offline | Richer than whiptail, including long-text-oriented widgets, but still subprocess-driven and not an application model | Better widgets do not cure the monolithic shell-state and unit-test problems | Same shell composition risk; an extra host package expands deployment state | Reject |
| Python + stdlib `curses` | Verified in-place with CPython 3.8.10 and ncurses 6.2; zero third-party runtime packages | Low-level, so ZimScope must supply reusable table, form, viewport/pager, focus, and pagination widgets. `curses` exposes window/pad scrolling and resize APIs; Python documents `is_term_resized`, `resize_term`, and window `resize` behavior ([Python 3.9 `curses` reference](https://docs.python.org/3.9/library/curses.html)) | More UI code than a framework, but the application/service/registry/parser layers remain plain typed Python. A thin screen adapter makes rendering deterministic under a fake screen; a PTY suite covers real keys, cancel, and resize | No package resolver, no framework plugins, no shell UI; the UI can call only an injected application service | **Select** |
| Python + Textual | Textual 0.57.1 declares Python >=3.8, but current Textual declares Python >=3.9. Selecting it would freeze focal on an old framework line. Official 0.57.1 metadata also pulls Rich, markdown-it-py, and typing-extensions ([Textual 0.57.1 on PyPI](https://pypi.org/project/textual/0.57.1/); [current Textual on PyPI](https://pypi.org/project/textual/)) | Best candidate for built-in data table, navigation, forms, reactive resize, and long content; `DataTable` has arrow/page/home/end bindings ([Textual DataTable](https://textual.textualize.io/widgets/data_table/)) | Excellent automated Pilot and snapshot tests, including selectable terminal sizes ([Textual testing guide](https://textual.textualize.io/guide/testing/)) | Safe if properly layered, but a frozen framework plus transitive wheelhouse increases supply-chain and maintenance surface on the oldest supported host | Reject for focal v1; reconsider after the production OS/Python floor moves to a currently supported Textual line |
| Python + Urwid | Urwid 2.6.16 declares Python >3.7 but requires `typing-extensions` and `wcwidth`; current Urwid requires Python >=3.9. This again pins focal to an old line ([Urwid on PyPI](https://pypi.org/project/urwid/)) | Strong ListBox, edit/button widgets, focus management and smooth resize; its main loop re-queries display size after resize ([Urwid input/resize manual](https://urwid.org/manual/userinput.html)) | Mature composable widgets and an HTML screen generator improve testing, but there is no Textual-style first-party app pilot; migration away from the last Python-3.8-compatible line remains future work | Smaller than Textual but still adds a stale framework and two required packages to production | Strong fallback, but reject while verified stdlib curses meets the target |

Textual is the best developer-experience option in isolation. It is not the
best complete-system option for this v1: the target interpreter forces an old
Textual release, while the current release has already raised its floor to
Python 3.9. Urwid has the same lifecycle shape. A vendored newer interpreter
would add a second Python security-update stream, a much larger offline bundle,
native-library compatibility work, and ambiguity about which account owns its
updates.

## Required curses architecture

The decision is viable only if the low-level terminal code is kept shallow:

1. Define a small `Screen`/`TerminalPort` protocol for dimensions, key reads,
   styled line writes, cursor visibility, and refresh.
2. Keep menu state, selection, paging, truncation, table column calculation,
   form values, validation errors, and navigation history in plain Python
   view-models. They must not import `curses`.
3. Put the actual `curses` calls in one adapter. Use `curses.wrapper` so terminal
   modes are restored on normal return and exceptions; handle `KEY_RESIZE`,
   recalculate the layout, and show a minimum-size screen instead of drawing
   out of bounds.
4. Implement one reusable virtualized table with row selection, Page Up/Down,
   Home/End, column clipping, and an explicit page/result limit. Do not render
   all rows.
5. Implement one reusable internal read-only viewer for long logs, command
   previews, headers, and optional message-body display. This avoids passing
   sensitive content to an external pager process or temporary file.
6. Run commands outside the curses adapter through the injected service layer.
   The UI chooses only a registry action ID; it never chooses a binary,
   subcommand, or argv prefix.
7. Restore the terminal on `SIGINT`/`SIGTERM`; cancellation signals the runner,
   which terminates its already-started argv-only subprocess group and returns
   a typed cancelled result.

This keeps curses complexity confined to presentation. Root-versus-zimbra
behavior remains entirely in the runner selection layer, so UI tests cannot
accidentally execute Zimbra commands.

## Pinning, test, and offline-package policy

### Production

- Runtime dependency lock: **empty**. Production imports only the standard
  library and ZimScope modules.
- Installer preflight: require Linux, `/usr/bin/python3`, Python >=3.8, a
  successful `import curses`, UTF-8 locale capability, and a terminal when
  launching the TUI. Also provide non-interactive `--help`, `--version`, and
  `--dry-run` paths that do not initialize curses.
- The tar archive is immutable and versioned; publish its SHA-256 checksum.
  Installation verifies the manifest before copying. The artifact contains no
  tests, fixture-mutator code, wheel cache, credentials, or host-derived data.
- Do not compile or download anything on the Zimbra server. The `.pyz` executes
  against the already verified system extension modules.

### Development and CI

- Keep build/test tools out of project runtime dependencies.
- Maintain exact, fully transitive, SHA-256-hashed lock files, with a dedicated
  Python-3.8 lock lane when a tool's latest version drops 3.8. Hash checking is
  all-or-nothing: pip requires every requirement and dependency to be pinned
  when `--require-hashes` is used
  ([pip secure-install documentation](https://pip.pypa.io/en/stable/topics/secure-installs/)).
- Build a development wheelhouse ahead of time with binary wheels only. pip
  documents that `pip download` can target another interpreter/platform and
  that the resulting directory can be used for offline installation
  ([`pip download`](https://pip.pypa.io/en/stable/cli/pip_download/)). Validate
  offline mode with `--no-index --find-links`; pip's user guide documents this
  local-wheel installation pattern
  ([pip user guide](https://pip.pypa.io/en/stable/user_guide/)).
- Unit-test view-models and render plans with a fake terminal; test the curses
  adapter in a PTY. Required PTY cases are keyboard navigation, cancel/back,
  empty and invalid forms, result-not-found, timeout/error presentation,
  Unicode/Turkish text, long rows, narrow/minimum size, repeated resize, SIGINT,
  and both root/zimbra service contexts using a mock backend.
- Run the full suite on CPython 3.8.10 before releasing the focal artifact.
  Newer-Python CI is useful for forward compatibility but does not replace that
  gate.

## Consequences and revisit trigger

The cost is a small in-repository widget layer and more deliberate terminal
testing. The benefit is a minimal, auditable production artifact whose runtime
dependency graph is the target OS itself. This aligns with ZimScope's safety
model: production risk should concentrate in the typed action registry,
validation, parsers, and subprocess runner, not in shell orchestration or a
frozen third-party UI framework.

Reopen this decision when the minimum supported Zimbra host moves to a
maintained Python version accepted by the current Textual release. At that
point, prototype the existing screen/service interface with current Textual and
compare migration cost, offline wheelhouse size, startup behavior under both
accounts, terminal compatibility, and the complete UI test suite. A future web
interface should consume the same application service and read-only action
registry; it is not a reason to select Textual 0.57.1 now.
