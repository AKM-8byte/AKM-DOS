[Türkçe](README.md) | **English**

# AKM-DOS

AKM-DOS is an experimental, Windows-oriented command system and mini desktop environment developed in Python.

The project aims to bring together a terminal-based command system, a simple file explorer and several small desktop applications.

This working copy is at **0.8 Alpha — Boot / BIOS / Desktop Foundation**.
It includes a traditional BIOS/POST, local Boot/Login and a PySide6 interface based on the Figma AKM Desktop design, all built on the shared Core. The Shell and older standalone applications are retained.

## Features

- Command-line interface
- Simple calculator
- Launch Windows Device Manager
- Launch existing AKM Python applications from the Shell
- List, create, read and delete user files
- Change console colors
- Tkinter-based file explorer
- Simple notepad
- Digital clock
- PyQt5-based web browser
- Boot screen and sound effect
- GUI-independent `AKMCore`, Event, Settings, FileSystem and Platform services
- Atomic JSON settings storage and persistent username
- Logical `AKM:/` file paths and a protected System area
- Core-driven boot, error display and explicit retry
- Taskbar and movable Terminal/System/Settings windows in the Figma AKM Desktop design
- Persistent full-screen or windowed mode selection on first launch
- Original 3.6-second startup sound with documented provenance

The `cmd` and `calistir` commands were removed in the 0.6 Shell branch; 0.7 does not restore them. Existing Explorer, Browser and Notepad launchers are retained.

## Project structure

```text
AKM-DOS/
├── main.py
├── akm/
│   ├── core.py
│   ├── gui/                 # Boot, BIOS, Desktop and audio adapter
│   ├── version.py
│   ├── services/
│   │   ├── events.py
│   │   ├── settings.py
│   │   ├── filesystem.py
│   │   └── platform.py
│   ├── platform/windows.py
│   └── shell/commands/filesystem.py
├── tests/
├── ARCHITECTURE.md
├── baslangıç.py
├── aka.py
├── mvekr.py
├── assets/                  # Original sound and Figma SVGs
├── tools/                   # Audio generation and visual preview
├── hatakyt.txt
├── Programs/
│   ├── calculator.py
│   ├── clock.py
│   ├── notepad.py
│   └── webbrowser.py
└── requirements.txt
```

## Requirements

- Python 3.10 or later (development tests were run with Python 3.12)
- Windows
- `pip`

The project uses some Windows-specific features:

- `os.startfile()`
- `cls`
- `color`
- `devmgmt.msc`
- Windows DPI APIs

It is therefore not expected to run directly on Linux or macOS.

## Installation

Clone the repository:

```bash
git clone https://github.com/AKM-8byte/AKM-DOS.git
cd AKM-DOS
```

Install the required Python packages:

```bash
pip install -r requirements.txt
```

`requirements.txt` contains packages used by the older standalone applications. **The Shell and Core use only the Python standard library.** For the new 0.8 GUI:

```bash
pip install -r requirements-gui.txt
```

In the development environment, PySide6 is installed in the project's `.venv`. The older Tkinter/PyQt5 applications have not been modified.

## Running

To launch with the boot screen:

```bash
python "baslangıç.py"
```

If you are using a local `.venv`, run in Windows PowerShell:

```powershell
.\.venv\Scripts\python.exe "baslangıç.py"
```

BIOS/POST starts automatically, displays the actual platform/service statuses and then proceeds to Boot/Login. FileSystem displays `NOT_STARTED` until the user session begins. If a saved/legacy user exists, that profile is preserved; on first launch, a username is requested. The current single-user system does not authenticate passwords, so no decorative password field is displayed.

On first launch, select full-screen (Tam Ekran) or windowed (Pencere Modu) mode. Your preference is stored atomically as `gui.display_mode` through the Settings Service. It is applied automatically on subsequent launches; full-screen uses genuine Qt fullscreen. You can change the setting later through AKM menu → Settings / Display. Resetting the preference brings the prompt back. If saving fails, the previous setting and display mode are preserved.

`ENTER SYSTEM` starts the user session and FileSystem, then transitions to the Desktop with the original sound. In case of an error, settings are preserved and an explicit retry is offered. Audio failure does not prevent silent startup.

Terminal, System and Settings are separate windows within the same desktop. Drag the title bar to move them; `_` minimizes, the taskbar icon restores, `□` maximizes/restores and `×` closes only the corresponding window. Clicking a window brings it to the front. After closing the Terminal, reopen it using the desktop shortcut; the same Core and Shell working location are preserved.

Type a command in Terminal and press Enter; `yardım` lists the available GUI commands, and `status` shows actual service statuses. `/` + Enter opens the AKM menu; menu search filters applications. The exit command closes AKM-DOS.
The new Explorer is planned for 0.9 and the application system for 0.10. Files/Notes Desktop windows have not been added; existing apps are accessible from the Shell.
CPU/RAM/disk measurements are not fabricated. Consolas/Segoe UI are used when IBM Plex Mono/Inter are unavailable.

Sound source and license information: [assets/audio/README.md](assets/audio/README.md).

To launch the command system directly:

```bash
python main.py
```

To open the file explorer directly:

```bash
python aka.py
```

## Selected commands

Command names remain as implemented in the application.

| Command | Description |
|---|---|
| `yardım` | List available commands |
| `sürüm` | Display the AKS version |
| `hesap` | Open the simple calculator |
| `aygıtlar` | Open Windows Device Manager |
| `dir` / `ls` | List directory contents |
| `cd`, `pwd` | Change / display current directory |
| `mkdir`, `touch` | Create a directory / file |
| `type` / `cat` | Read a UTF-8 text file |
| `sil` / `del` | Delete a file or empty directory |
| `systeminfo` | Display platform and Python information |
| `settings` | Show shared JSON settings |
| `settings get <key>` | Read a setting |
| `settings set <key> <value>` | Save a JSON value or text |
| `web` | Open AKM Browser |
| `aka` | Open the AKS File Explorer |
| `renk` | Change console color |
| `temizle` | Clear the console |
| `kapat` | Close the program |

## File paths and data protection

| Logical path | Physical location |
|---|---|
| `AKM:/User` | Existing `Users/<username>` |
| `AKM:/Programs` | Existing `Programs/` |
| `AKM:/System` | `Data/System/` — protected from Shell/API writes |
| `AKM:/Drives` | Logical list of drives discovered by the Platform Service |
| `AKM:/Drives/C:/` | Actual `C:/` drive |

Examples:

```text
dir AKM:/
cd AKM:/User/Documents
mkdir "My Games"
touch "My Games/readme.txt"
settings set theme classic
settings get theme
```

In the first FileSystem version, write/delete operations are restricted to the User and Programs areas. Physical paths and drive bridges outside these areas are read-only; the System area and mount roots are protected. This is an intentional change from 0.6's unrestricted writes to physical paths. Controlled physical-drive write permissions have not been implemented.

The username is obtained in order from legacy `Kullanıcı/kullanıcı_ad.txt`, `user.name` in `Data/settings.json`, then a single existing 0.6 `profile.txt`. If multiple legacy profiles exist, no automatic selection is made; a name is requested and folders are preserved. Files are not moved or deleted, and no new multi-user system is created.

Settings are stored in `Data/settings.json`. New Shell errors are logged with timestamps and tracebacks in `Data/logs/shell.log`. Invalid JSON is not automatically reset; an explicit startup error is displayed. The older `hatakyt.txt` and its reader `mvekr.py` are retained. Personal working data in `Data/`, `Users/` and `Kullanıcı/` is not tracked by Git.

`settings set theme classic` only saves the setting; it does not yet change the GUI theme. `user.name` cannot be changed through the Shell during an active session.

## Tests

```bash
python -m unittest discover -s tests -v
```

For GUI tests, run the same command with an interpreter that has PySide6 installed:

```powershell
.\.venv\Scripts\python.exe -m unittest discover -s tests -v
.\.venv\Scripts\python.exe tools/render_gui_preview.py
```

Without PySide6, only Qt integration tests are skipped; Core/Shell and boot model tests run. Visual previews are generated under `artifacts/0.8-redesign/`, using temporary user data and without audio playback.

Tests run in temporary folders and do not modify actual user files.
Qt tests verify the BIOS/login flow, persistent display settings, window dragging, closing, minimizing, restoring and focusing.
Application launch, console color and Device Manager calls are verified using mocks.
Windows path redirection checks use symlinks or junctions; if the environment prevents both, the relevant tests are explicitly skipped.

## Core Foundation limitations

The Event Service is synchronous and runs in the same process. A faulty listener does not stop other listeners or a completed file operation. The older Explorer runs in a separate process and is not yet connected to the Core. As a result, Shell changes do not yet automatically refresh the Explorer.

The FileSystem access boundary is not a secure Python sandbox. Legacy GUI applications continue to use host APIs directly. Process/App/Window/Package services, recovery and a Linux backend are future stages. The new Desktop uses only the shared services.

## Technologies

- Python
- Tkinter
- PyQt5
- PyQtWebEngine
- PyAutoGUI
- PySide6 (0.8 GUI)

## Project status

The project is experimental and under development. The codebase may contain remnants of earlier prototypes and areas for improvement.

## Development ideas

- Make the command system modular
- Add command history
- Store user settings with JSON or SQLite
- Improve the file explorer
- Improve error handling
- Create a platform-independent architecture for Linux support

## License

AKM-DOS is licensed under the **GNU General Public License v3.0 or later (GPL-3.0-or-later)**.

Copyright (C) 2026 Ahmet Kayra

See the [LICENSE](LICENSE) file for details.
