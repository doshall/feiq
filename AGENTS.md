# AGENTS.md

## Cursor Cloud specific instructions

### What this project is
This repo is **FeiQ (mac版飞秋)** — a **macOS-only** Qt5/C++ desktop LAN instant‑messaging
client implementing the IPMsg / 飞鸽传书 protocol. It is a GUI app (`QApplication`,
`TARGET = feiq`, `TEMPLATE = app`) built with **qmake** from `feiq.pro`. There is no
backend service: peers talk directly over **UDP/TCP port 2425** on the LAN. Local state is
a SQLite DB + an INI config at `~/.feiq_setting.ini` (see `readme.md`).

There is no `package.json`, `Makefile`, `CMakeLists.txt`, test suite, or linter config in
the repo — the only build definition is `feiq.pro`.

### Canonical build / run (macOS — the supported platform)
```bash
qmake feiq.pro      # generate the Makefile
make                # build -> feiq.app
```
Run by launching `feiq.app`. End‑to‑end messaging needs a second IPMsg/飞秋 peer reachable
on UDP/TCP **2425** on the same broadcast domain. There are no automated tests or lint.

### IMPORTANT: this codebase does NOT build or run on the Linux Cloud VM
The Cloud Agent VM is Linux, but the source is macOS‑specific and uses APIs that do not
exist on Linux. Building requires source modifications (out of scope for env setup). Known
macOS‑only spots:
- `mainwindow.cpp` unconditionally `#include <QtMac>` (Qt `macextras`, macOS‑only).
- `feiqlib/udpcommu.cpp` uses `<net/if_dl.h>`, `<sys/sysctl.h>`, `sockaddr_dl` to read the
  MAC address (BSD/macOS only; Linux would use `getifaddrs`/`AF_PACKET`).
- `feiqlib/content.h` reads `struct stat::st_mtimespec` (macOS; Linux uses `st_mtim`).
- `feiqlib/encoding.cpp` uses `unique_ptr` without `#include <memory>` (compiles under
  macOS libc++ via transitive includes, fails under Linux libstdc++).

The Qt5 toolchain itself works on the VM: `qmake` parses `feiq.pro`, `uic` generates the
UI headers, and the platform‑portable translation units (e.g. `feiqlib/utils.cpp`,
`emoji.cpp`, `settings.cpp`) compile cleanly. Only the macOS‑specific units fail to build.

To actually build/run/test this app, use a **macOS** machine with Qt5 (`brew install qt@5`)
plus `sqlite3`/`iconv`, then run the canonical build above.
