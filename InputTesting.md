# InputTesting

`InputTesting/debug_inputs.py` is an interactive diagnostic tool for determining which Windows input method successfully sends a key-hold event to the Elite: Dangerous client window. It tests four distinct approaches in isolation so you can identify which one the game accepts on your system.

**Platform: Windows only.** All four methods rely on Windows-specific APIs.

---

## Install

```
pip install pydirectinput pyautogui pywin32
```

Run as Administrator — some input methods require elevated privileges to set a foreground window.

---

## Usage

```
python InputTesting/debug_inputs.py
```

The script prints a menu:

```
==================================================
      Elite Dangerous Input Diagnostic Tool
==================================================
Select an input method to test holding the Numpad '+' key:
 1. pydirectinput (Hardware Simulation via SendInput)
 2. pyautogui (Alternative Hardware Simulation)
 3. win32api.keybd_event (Low-Level WinAPI Hardware Event)
 4. win32api.PostMessage (Direct Window Message)

 0. Exit
==================================================
Enter your choice:
```

Select a number. The chosen method will:

1. Search all top-level windows for one whose title contains `"Elite - Dangerous (CLIENT)"`.
2. Bring that window to the foreground (`win32gui.SetForegroundWindow`).
3. Wait 2 seconds (configurable — `DELAY_BEFORE_PRESS_S`).
4. Hold the **Numpad `+`** key down for 6 seconds (configurable — `HOLD_DURATION_S`), then release it.

After each test the menu returns. Enter `0` to exit.

---

## What each method does

| # | Method | API | Notes |
|---|---|---|---|
| 1 | `pydirectinput` | Win32 `SendInput` wrapper | Simulates input at the DirectInput scan-code level. Key name: `'add'` (numpad plus). |
| 2 | `pyautogui` | Win32 `SendInput` wrapper (alternative implementation) | Same underlying API as method 1; useful as a cross-check if method 1 behaves unexpectedly. |
| 3 | `win32api.keybd_event` | Low-level `keybd_event` WinAPI | Older API; uses `KEYEVENTF_EXTENDEDKEY` flag. Deprecated in favour of `SendInput` but still accepted by many applications. Virtual key code: `VK_ADD`. |
| 4 | `win32api.PostMessage` | `WM_KEYDOWN` / `WM_KEYUP` window messages | Sends messages directly to the window handle rather than to the hardware input queue. Many games actively ignore or reject this method, but it is included for completeness. |

---

## Configuration

All tuneable values are constants at the top of `debug_inputs.py`:

| Constant | Default | Description |
|---|---|---|
| `WINDOW_TITLE_CONTAINS` | `"Elite - Dangerous (CLIENT)"` | Substring used to find the game window. Must match the actual window title. |
| `TARGET_KEY_PYDIRECTINPUT` | `'add'` | Key name for pydirectinput / pyautogui (numpad `+`). |
| `TARGET_KEY_WIN32` | `win32con.VK_ADD` | Virtual key code for methods 3 and 4. |
| `HOLD_DURATION_S` | `6.0` | Seconds to hold the key down. |
| `DELAY_BEFORE_PRESS_S` | `2.0` | Seconds to wait after focusing the window before pressing the key (gives you time to confirm focus took effect). |

---

## Troubleshooting

**"Could not find a window with title containing 'Elite - Dangerous (CLIENT)'"**
The game is not running, or the window title does not match exactly. Open Task Manager, find the Elite Dangerous window, and verify its title string. Update `WINDOW_TITLE_CONTAINS` to match.

**"Could not set foreground window" / focus errors**
Run the script as Administrator. Windows restricts `SetForegroundWindow` calls from processes with lower privileges than the target window.

**Method works in the script but key has no effect in-game**
Different injection APIs are delivered at different layers of the Windows input stack. The tool exists to test which method registers in your setup. Method 4 (PostMessage) posts directly to the window queue and many applications ignore synthesized messages.

**Key fires but game doesn't respond**
The game may need to be in the foreground AND the Elite keybinding for that key may not be set. Verify your keybinding in the game's controls options.
