# Audio Listener

`audio_listener/audio_listener.py` polls Windows audio sessions to detect whether configured Elite: Dangerous client windows have active audio output. When all configured windows are producing audio, it prints `TRUE` to stdout and the process exits (Python's default exit code `0` — there is no explicit `sys.exit` call in the script).

**Platform: Windows only.** Depends on the Windows Core Audio API via pycaw.

---

## Install

```
pip install pywin32 pycaw
```

---

## Configuration

Configuration is a `CONFIG` dict at the top of `audio_listener.py`:

| Key | Default | Description |
|---|---|---|
| `window_title_contains` | `"Elite - Dangerous (CLIENT)"` | Substring used to find Elite Dangerous windows. Must match the actual window title. |
| `commanders` | `["YourCommander", "AltCommander"]` | List of commander name strings. Each is matched against window titles (case-insensitive). Replace with your actual commander names. |

**Edit the `commanders` list** to reflect the commander names shown in your Elite Dangerous window titles. A window matches if any commander name appears in its title (case-insensitive).

---

## Known source bug

`find_target_windows()` uses `win32api.OpenProcess` and `win32con.PROCESS_QUERY_INFORMATION` (line ~34) but neither `win32api` nor `win32con` is imported at the top of the file (imports lines 1–16 include `win32gui` and `win32process` only). The script will crash with `NameError: name 'win32api' is not defined` at the first window enumeration call.

`pip install pywin32` installs the package correctly — the bug is that the import statements are missing from the file itself. Until fixed upstream, add these two imports:

```python
import win32api
import win32con
```

---

## Usage

```
python audio_listener/audio_listener.py
```

The script runs in a polling loop (1-second intervals). On each iteration:

1. Calls `find_target_windows()` — enumerates all top-level windows via `win32gui.EnumWindows`, compares each window title against the configured commander names.
2. If no matching windows are found, waits 1 second and retries.
3. For each matched window, gets its PID and calls `has_audio_activity(pid)`.
4. `has_audio_activity` fetches all audio sessions via `pycaw.AudioUtilities.GetAllSessions()` and checks whether any session belongs to that PID with `State == 1` (active/playing).
5. If **all** matched windows have active audio: prints `TRUE` and the process ends (default Python exit code `0`).
6. If any window lacks active audio: waits 1 second and polls again.

The script runs indefinitely until all conditions are met or it is interrupted (Ctrl+C). It does **not** time out.

### Exit behaviour

| Condition | Output | Exit code |
|---|---|---|
| All configured windows have active audio | `TRUE` | `0` (default Python exit — no `sys.exit` in source) |
| Interrupted by Ctrl+C | (nothing) | non-zero (KeyboardInterrupt propagates) |
| Unhandled exception in loop | Loop continues silently (`except Exception: continue`) | Never exits on exception |

---

## How window matching works

`find_target_windows()` iterates all windows and, for each one whose title contains a configured commander name:
- Appends `(hwnd, title, commander_name)` to the results list.

The matching logic in source also includes a condition for a `"primary"` commander (a `"primary"` string in the commander name triggers a fallback path that matches the generic `window_title_contains` string) — but only when no other commander name already matched the window title. If you are not using a `"primary"` entry in your commanders list, this path is never triggered.

---

## Troubleshooting

**Script runs but never exits**
One or more configured windows are not producing audio. Verify:
- Elite Dangerous is running and has audio enabled (not muted in the Windows Volume Mixer).
- The commander names in `CONFIG["commanders"]` match the strings that appear in your game window titles. Check the exact window title in Task Manager.

**No windows found (loop spins immediately)**
`find_target_windows()` is not matching any windows. Check:
- Elite Dangerous is running.
- The commander names in `CONFIG["commanders"]` match the window title. Commander names appear in the title only when you are logged in to the game — the title changes as you progress through the login flow.

**`pycaw` not found**
`pip install pycaw`. pycaw requires the Windows Core Audio API and will not install or function on Linux / macOS.

**`win32api` not found**
`pip install pywin32`. After installing, you may need to run the post-install script: `python Scripts/pywin32_postinstall.py -install` (inside your venv's Scripts directory).

**Audio sessions not detected despite audio playing**
Some audio renderers (e.g., WASAPI exclusive mode) may not appear in `AudioUtilities.GetAllSessions()`. Try switching Elite Dangerous to a standard audio output mode in the game's audio settings.
