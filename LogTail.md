# LogTail

`LogTail/logtail.py` monitors Elite: Dangerous Odyssey journal files in real time. It counts every event type emitted by the game, persists the counts between sessions, and — as a bit of fun — screams loudly if the string `RAXXLA` ever appears in a journal line.

---

## Install

**Requirements:** Python 3.9+, Windows / Linux / macOS (journal path is derived from `Path.home()`).

```
pip install watchdog
```

No other third-party dependencies.

---

## Usage

```
python LogTail/logtail.py
```

The script starts, prints the journal folder it is monitoring and the path it will use to persist event counts, then waits. While running, the terminal refreshes every 2 seconds with a live count of every event type seen since the persistent count file was last reset.

Stop with **Ctrl+C**. On exit, the final sorted event counts are printed to the terminal and saved to the persistent file.

### RAXXLA detection

If any journal line contains the string `RAXXLA` (case-insensitive comparison via `.upper()`), the script:

1. Logs a `CRITICAL`-level message with the full raw JSON line.
2. Prints a loud banner to the terminal.
3. Sets an internal threading event that causes the main loop to exit cleanly instead of waiting for the next Ctrl+C.

---

## Configuration

All configuration is in the `CONFIG` dict at the top of `logtail.py`:

| Key | Default | Description |
|---|---|---|
| `journal_folder` | `~/Saved Games/Frontier Developments/Elite Dangerous` | The directory that Elite Dangerous writes journal files to. Change this if your install is non-standard. |
| `save_file` | `%APPDATA%\EDLogTail\event_counts.json` | Where event counts are persisted between runs. The directory is created automatically if it does not exist. |

To reset all counts, delete `event_counts.json`.

### Journal folder location

The default path is correct for a standard Elite Dangerous install on Windows. On Linux (Proton), the path is typically inside the Steam compatdata prefix. You will need to edit `journal_folder` in the config dict if the file is elsewhere.

---

## How it works

1. On startup, `logtail.py` loads any existing `event_counts.json` into memory.
2. It finds the most recent `Journal.*.log` file in the journal folder and begins watching from its current end (it does not re-process past entries on startup).
3. A `watchdog` filesystem observer monitors the journal folder. When a `Journal.*.log` file is modified, new lines are read from the last known file position. When a new `Journal.*.log` file is created (i.e., a new game session starts), it switches to that file and begins from the beginning.
4. Each new line is parsed as JSON. The `event` field value is incremented in the in-memory count dict.
5. The main loop clears the terminal and reprints all counts every 2 seconds.
6. On Ctrl+C (or RAXXLA detection), the observer is stopped gracefully, counts are saved to disk, and the final sorted list is printed.

---

## Files written

| File | Location | Contents |
|---|---|---|
| `event_counts.json` | `%APPDATA%\EDLogTail\` (Windows) | JSON dict of `{ "EventType": count }`. Accumulated across all sessions. |
| `elite_log_tail.log` | Working directory where you run the script | Standard Python logging output at INFO level. Useful for diagnosing watchdog issues. |

---

## Troubleshooting

**"Journal folder not found"**
The journal folder does not exist at the expected path. Edit `journal_folder` in the config dict at the top of `logtail.py` to match your actual installation path.

**"No journal files found"**
The folder exists but contains no `Journal.*.log` files. Elite Dangerous has not been run yet, or the path is pointing at the wrong directory. Launch the game at least once to generate a journal file, then restart the script.

**Counts not persisting between runs**
Check that `%APPDATA%\EDLogTail\` is writable. The script logs an error if saving fails — check `elite_log_tail.log` for details.

**Terminal flickers excessively**
The refresh interval is `time.sleep(2)` in the main loop. Increase it if needed. The clear-screen call uses `subprocess.run('cls' ...)` on Windows and `subprocess.run('clear' ...)` on Linux/macOS.

**watchdog not found**
Run `pip install watchdog` in the same environment you use to run the script.
