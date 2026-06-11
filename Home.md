# EDPY Wiki

**EDPY** is a collection of Python scripts and shell wrappers for use alongside *Elite: Dangerous*. These are out-of-game tools — monitoring, diagnostics, and notification utilities. No script in this repo injects input into a live game session without explicit, manual user action at a terminal.

Author: Quadstronaut Green ([Quadstronaut](https://github.com/Quadstronaut)) — MIT licensed.

---

## Scripts at a glance

| Script | What it does | Platform |
|---|---|---|
| [`logtail.py`](LogTail) | Real-time journal monitor; counts event types, persists state, alerts on RAXXLA | Win / Linux / macOS |
| [`rackham_wine.py`](Rackham-Wine) | Headless price scraper for Rackham's Peak Wine; Discord webhook on threshold breach | Linux (cron) |
| [`wrapper_rackham_wine.sh`](Rackham-Wine) | Cron deployment wrapper for rackham_wine.py (xvfb-run, no venv — calls /usr/bin/python3 directly; contains placeholder paths — edit before use) | Linux |
| [`debug_inputs.py`](InputTesting) | Four-method Windows input diagnostic tool for the Elite Dangerous client window | Windows only |
| [`constrained_windowtitles.py`](WindowTitles) | Polls EliteDangerous64.exe window title via process enumeration (pywin32) | Windows only |
| [`pygetwindow_windowtitles.py`](WindowTitles) | Alternative window-title poller using psutil + pygetwindow | Windows only |
| [`rich_windowtitles.py`](WindowTitles) | Process search and real-time display via Rich table (cross-platform) | Win / Linux / macOS |
| [`audio_listener.py`](Audio-Listener) | Detects active audio output from specified Elite Dangerous client windows (pycaw) | Windows only |

---

## Quick navigation

- [LogTail](LogTail) — install, usage, configuration, troubleshooting
- [Rackham Wine](Rackham-Wine) — install, configuration (.env), cron setup, troubleshooting
- [InputTesting](InputTesting) — install, usage, what each method tests, troubleshooting
- [WindowTitles](WindowTitles) — three scripts, when to use which, install, usage
- [Audio Listener](Audio-Listener) — install, configuration, usage, troubleshooting
- [Contributing](Contributing)

---

## Repository layout

```
EDPY/
├── LogTail/
│   └── logtail.py
├── Rackham_Wine/
│   ├── rackham_wine.py
│   ├── wrapper_rackham_wine.sh
│   └── README.md
├── InputTesting/
│   └── debug_inputs.py
├── WindowTitles/
│   ├── constrained_windowtitles.py
│   ├── pygetwindow_windowtitles.py
│   └── rich_windowtitles.py
├── audio_listener/
│   └── audio_listener.py
└── README.md
```
