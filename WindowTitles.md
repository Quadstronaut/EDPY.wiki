# WindowTitles

`WindowTitles/` contains three scripts that each approach the problem of finding and reading the Elite: Dangerous window title differently. They are comparison/diagnostic scripts — pick the one that works for your use case.

---

## Scripts

| Script | Approach | Platform |
|---|---|---|
| `constrained_windowtitles.py` | Enumerates all windows, filters by process executable name (`EliteDangerous64.exe`) using pywin32, polls every 3 s | Windows only |
| `pygetwindow_windowtitles.py` | Iterates psutil processes looking for `EliteDangerous64.exe`, then matches windows by title substring using pygetwindow, polls every 0.5 s | Windows only |
| `rich_windowtitles.py` | Prompts for a search string; searches all running processes by name and renders matches in a Rich terminal table refreshing every 0.5 s. **Not ED-specific.** | Windows / Linux / macOS |

---

## Install

### constrained_windowtitles.py

```
pip install pywin32
```

### pygetwindow_windowtitles.py

```
pip install psutil pygetwindow
```

### rich_windowtitles.py

```
pip install psutil rich
```

---

## Usage

### constrained_windowtitles.py

```
python WindowTitles/constrained_windowtitles.py
```

Polls every 3 seconds. Each poll:
1. Enumerates all visible top-level windows.
2. For each window, opens the owning process and checks whether the executable path contains `EliteDangerous64.exe`.
3. If matched, logs the window title at INFO level.
4. If not found, logs `"EliteDangerous64.exe process is not currently running."`.

This is the most precise approach — it identifies the game by executable, not by guessing from the window title string.

### pygetwindow_windowtitles.py

```
python WindowTitles/pygetwindow_windowtitles.py
```

Polls every 0.5 seconds. Each poll:
1. Iterates `psutil.process_iter` looking for a process named exactly `EliteDangerous64.exe`.
2. If found, fetches all windows via `gw.getWindowsWithTitle(None)` and scans for one whose title contains `'Elite Dangerous'`.
3. Prints the window title if found, otherwise prints that the process is running but has no accessible title.

**Note:** `gw.getWindowsWithTitle(None)` fetches all windows (the `None` argument is a quirk of pygetwindow's API — it does not filter). The subsequent loop does the filtering.

### rich_windowtitles.py

```
python WindowTitles/rich_windowtitles.py
```

Prompts for a search string at startup (e.g., `"elite"`). Then polls every 0.5 s and renders all matching processes in a Rich table with columns: PID, Process Name, Main Window Title, Executable Path.

**Important:** The "Main Window Title" column always shows `"Available"` — it is a placeholder. The source code has a comment noting this requires a separate library and has not been implemented. If you need the actual window title, use `constrained_windowtitles.py` instead.

This script is useful for confirming which PID(s) Elite Dangerous is running under and what executable paths they map to — not for reading live window titles.

---

## When to use which

| Goal | Use |
|---|---|
| Read the live Elite Dangerous window title reliably | `constrained_windowtitles.py` |
| Quick check if Elite is running and get a title approximation | `pygetwindow_windowtitles.py` |
| Find a process by name and see its PID / exe path | `rich_windowtitles.py` |
| Cross-platform process search | `rich_windowtitles.py` (Linux / macOS — window title column not available) |

---

## Troubleshooting

**constrained_windowtitles.py: "not currently running" even when Elite is open**
The script opens each process with `PROCESS_QUERY_INFORMATION | PROCESS_VM_READ`. It silently catches and ignores `Exception` on processes that deny access (common for elevated or system processes). If Elite is running as Administrator and your script is not, `OpenProcess` will fail silently and the game window will be missed. Run the script as Administrator.

**pygetwindow_windowtitles.py: "process is not currently running" when it is**
`psutil.process_iter` checks the process name exactly (`'EliteDangerous64.exe'`). Verify the process name in Task Manager — it may differ on non-standard installs.

**rich_windowtitles.py: window title always shows "Available"**
This is a known limitation in the source code. The column is a placeholder. Use `constrained_windowtitles.py` for actual window title data.

**pygetwindow not found**
`pip install pygetwindow`. On Linux this will install but window enumeration will not work — pygetwindow's Linux support requires additional configuration.
