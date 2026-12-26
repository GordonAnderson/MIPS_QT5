# MIPS QT5

**Host application for the MIPS modular instrument control platform —
Qt 5.15 build for Windows 7 and older Windows 10.**

> **Why this repository exists.** The main MIPS host application,
> [MIPS_QT6](https://github.com/GordonAnderson/MIPS_QT6), is built with Qt 6,
> which requires Windows 10 version 1809 or later. Some MIPS systems are
> still run from computers with **Windows 7 SP1 (64-bit)** or **Windows 10
> versions older than 1809**. MIPS_QT5 is a copy of MIPS_QT6 ported to
> **Qt 5.15**, the last Qt release that supports those systems.
>
> - **On Windows 10 (1809 or later), Windows 11 or macOS, use
>   [MIPS_QT6](https://github.com/GordonAnderson/MIPS_QT6/releases).** It is the
>   actively developed version.
> - **Use MIPS_QT5 only on older Windows machines** that cannot run the Qt 6
>   build.
>
> The two repositories are maintained separately and may drift apart over
> time; fixes are carried over from MIPS_QT6 as needed.

## Current release

**[V2.25-qt5](https://github.com/GordonAnderson/MIPS_QT5/releases/tag/V2.25-qt5)**
(pre-release, field test) — MIPS host application 2.25 built with Qt 5.15.2
for Windows 7 SP1 x64 and pre-1809 Windows 10, from the MIPS_QT6 2.25
development code (`dev` branch, December 2026). The Help → About box shows
version **2.25-qt5**.

This build is **not code-signed**, so Windows shows an "unknown publisher" or
SmartScreen warning the first time it runs (see Installation below).

---

## About MIPS

MIPS (Module Intelligent Power Supplies) controllers are used in scientific
instruments — particularly mass spectrometry and ion mobility systems — to
generate and control high-voltage DC bias outputs, RF drive signals,
traveling-wave ion guides, FAIMS separation fields, and precisely timed pulse
sequences. This desktop application is the primary interface between a
host computer and one or more MIPS controllers.

---

## Features

- **Connect via USB, Wi-Fi, or Ethernet** to one or multiple MIPS controllers simultaneously
- **Tab-based module control** — each detected hardware module gets its own dynamically created tab
- **Custom control panels** — build fully graphical instrument interfaces from plain-text `.cfg` files, with no C++ required
- **ECMAScript scripting** — automate instrument operation with embedded JavaScript
- **Real-time ADC acquisition** — up to 1 MHz sample rate
- **Timing generator** — clock-accurate pulse sequence editor for ion injection, trapping, and release sequences
- **TCP server** — remote control from external applications
- **ZMQ interface** — integrate with data acquisition software via ZeroMQ
- **Firmware upload** — program MIPS controllers directly from the host application

---

## Screenshots

| Main window — System tab | Custom control panel |
|---|---|
| <img src="MIPS_home_screen.png" width="400" alt="MIPS home screen"> | <img src="controlpanel.png" width="600" alt="Custom control panel"> |
---

## Supported Modules

| Module | Description |
|---|---|
| DC Bias | Up to 32 channels of precision DC voltage |
| RF Driver | RF frequency, amplitude, and auto-tuning |
| ARB | Arbitrary waveform generator |
| T-Wave | Traveling-wave ion guide |
| FAIMS | Field asymmetric ion mobility separation |
| DIO | 16 TTL outputs + 8 TTL inputs |
| ADC | High-speed analog data acquisition |
| Filament | Ionisation source current/voltage control |
| Compressor | Multi-pass ion-mobility compressor |
| ESI | Electrospray ionisation high-voltage |
| Modbus | Third-party peripheral integration |
| PSG | Pulse sequence generation |

---

## Requirements

| | |
|---|---|
| **Qt** | 5.15.2 (Qt 5.15 required; the Qt 6 build is in MIPS_QT6) |
| **IDE** | Qt Creator with a Qt 5.15.2 kit |
| **Compiler (Windows)** | MSVC 2019 (v142 toolset, `msvc2019_64` kit) — what Qt 5.15.2 is built with |
| **Compiler (macOS, test builds only)** | Xcode Clang, **x86_64** (Qt 5.15.2 for macOS is Intel-only; runs under Rosetta on Apple Silicon) |
| **Qt modules** | Core, Widgets, SerialPort, SerialBus, Network, PrintSupport, QML |
| **Required** | ZeroMQ + cppzmq (the `mips.ZMQ()` scripting interface is always built); on Windows, built for Windows 7 (`ZMQ_WIN32_WINNT=0x0601`) |
| **Device Scripts compiler** | Python 3.8.10 embeddable package on Windows (the last Python that runs on Windows 7), fetched by `tools/python/fetch_python.ps1` |

---

## Building from Source

### Clone

```bash
git clone https://github.com/GordonAnderson/MIPS_QT5.git
cd MIPS_QT5
```

### Qt Creator (recommended)

1. Open Qt Creator → **File → Open File or Project**
2. Select `MIPS.pro`
3. Choose a Qt 5.15.2 kit for your platform and click **Configure Project**
4. Press **Cmd+B** (macOS) or **Ctrl+B** (Windows/Linux) to build

### Command line (qmake)

```bash
qmake MIPS.pro
make -j$(nproc)
```

> **macOS note:** No USB drivers are required. Apple's built-in CDC serial
> driver handles the Arduino Due automatically.
>
> **Windows note:** Install the Arduino Due USB driver before connecting.
> Follow the guide at https://www.arduino.cc/en/Guide/ArduinoDue and point
> the installer to the `drivers/` folder.
>
> **Linux note:** Add your user to the `dialout` group before connecting:
> `sudo usermod -aG dialout $USER` then log out and back in.

### ZMQ support (required)

The `mips.ZMQ()` scripting interface requires ZeroMQ and cppzmq:

```bash
# macOS (Intel Homebrew in /usr/local, to match the x86_64 Qt 5.15.2 kit)
arch -x86_64 /usr/local/bin/brew install zeromq cppzmq

# Windows (see .github/workflows/build-windows.yml for the Windows 7 triplet)
vcpkg install zeromq:x64-windows cppzmq:x64-windows
```

The `MIPS.pro` already contains the correct `INCLUDEPATH` and `LIBS` entries
for both platforms — just install the libraries and rebuild.

### Windows builds on GitHub Actions

- **Build Windows (Qt 5.15 / Windows 7)** — test build; the result is the
  `MIPS-Windows-Qt5` artifact.
- **Release** — builds the same way and creates a GitHub release (with a
  pre-release option) containing `MIPS-Windows-<version>.zip`.

---

## Installation (pre-built)

Pre-built Windows 7 / older Windows 10 builds are on the
**[MIPS_QT5 releases page](https://github.com/GordonAnderson/MIPS_QT5/releases)**.
For current Windows and macOS, use the
**[MIPS_QT6 releases page](https://github.com/GordonAnderson/MIPS_QT6/releases)**.
Documentation is available at [www.GAACustom.com](https://www.gaacustom.com).

**Windows 7 SP1 x64 / Windows 10 before 1809:**

1. Download `MIPS-Windows-<version>.zip` from the releases page.
2. Right-click the zip → **Properties** → **Unblock** (the build is not
   code-signed), then unzip it to any folder, e.g. `C:\MIPS`.
3. Run `vc_redist.x64.exe` once to install the Microsoft Visual C++ runtime.
   On Windows 7 this needs Service Pack 1 and the Universal C Runtime update
   (KB2999226), which a fully updated Windows 7 already has.
4. Run `MIPS.exe` — no installer required. On Windows 10, if SmartScreen says
   "Windows protected your PC", choose **More info → Run anyway**.

---

## Documentation

| Document | Location |
|---|---|
| **User Manual** | [MIPS Resources repository](https://github.com/GordonAnderson/MIPS-Resources) |
| **Developer Guide** | [MIPS Resources repository](https://github.com/GordonAnderson/MIPS-Resources) |
| **In-app help** | Help menu → General Help or MIPS Commands |
| **Revision history** | [`Revision.md`](Revision.md) |

Example configuration files, scripts, and data files are also available in the
[MIPS Resources repository](https://github.com/GordonAnderson/MIPS-Resources).

---

## Custom Control Panels

Control panels are defined by plain-text `.cfg` files and loaded at runtime
via **Tools → Load configuration...**. A panel can:

- Display controls from multiple MIPS systems on one screen
- Bind any MIPS GET/SET command to a UI widget — no C++ required
- Run embedded JavaScript automation scripts
- Expose a TCP server for remote control from external software
- Communicate with external processes via ZeroMQ

See the [User Manual](https://github.com/GordonAnderson/MIPS-Resources) for
the complete `.cfg` syntax and scripting API reference.

---

## Contributing

Contributions are welcome. Please read the **Developer Guide** before making
changes — it covers the architecture, module widget pattern, coding
conventions, and the step-by-step checklist for adding a new hardware module.

**Quick summary of conventions used in this codebase:**

- C++17, modern connect syntax — no `SIGNAL`/`SLOT` macros in new code
- Qt 5 differences: use `QOverload<int>::of(&QComboBox::currentIndexChanged)`
  (overloaded in Qt 5) and `QCheckBox::stateChanged(int)` (Qt 5 has no
  `checkStateChanged`)
- `returnPressed` not `editingFinished` for user-entry line edits
- `nullptr` not `NULL`
- GAA-style file header block on every source file (see any `.cpp` for the template)
- `/*!` doc comment on every public function

**To contribute:**

1. Fork the repository
2. Create a feature branch: `git checkout -b feature/my-change`
3. Commit with a clear message: `feat: add MyModule support`
4. Open a Pull Request against `main`

**Reporting issues:** Please include your Qt version, platform, and MIPS
firmware version (`GVER` in the Terminal tab). See the Developer Guide for
the full bug report checklist.

---

## Project Status

MIPS QT5 is a **compatibility build** for older Windows. New features are
developed in [MIPS_QT6](https://github.com/GordonAnderson/MIPS_QT6) and carried
over to this repository when needed. See [`Revision.md`](Revision.md) for the
full change history going back to v1.0 (July 2015).

Current version: **2.25-qt5** (based on MIPS_QT6 2.25-dev)

Changes from MIPS_QT6 for Qt 5.15:

- Built with qmake (`MIPS.pro`); the Qt 6 `CMakeLists.txt` is not used
- Scripting uses `QJSEngine` from the Qt 5 QML module
- Qt 6-only APIs replaced with their Qt 5 equivalents (combo box / process
  signal overloads, check box `stateChanged`, mouse event positions, Modbus
  `QModbusRtuSerialMaster`)
- Windows: VS2019 toolset, ZeroMQ built for Windows 7, Python 3.8.10 for the
  Device Scripts compiler

We warmly welcome community partners who would like to contribute — whether
that's adding support for new hardware modules, improving the scripting API,
extending the custom control panel system, or helping with testing across
platforms. Please read the **Developer Guide** before diving in, and don't
hesitate to open an Issue to discuss ideas before writing code.

---

## Developer notes

This repository has one long-lived branch, `main`. To bring over changes from
MIPS_QT6:

1. Create a temporary branch from `main` and make the changes there.
2. Run **Build Windows (Qt 5.15 / Windows 7)** on that branch. It does not
   create a release.
3. Test the build on a Windows 7 computer.
4. Merge the branch into `main`, run **Release**, then **Sign Windows** if the
   release is to be signed.
5. Delete the temporary branch.

---

## Licence

This project is licensed under the **GNU General Public License v3.0** —
see the [`LICENSE`](LICENSE) file for details.

---

## Author

**Gordon Anderson**  
GAA Custom Electronics, LLC  
gaa@gaa-ce.com  
www.GAACustom.com
