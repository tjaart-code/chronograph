# O'Saurus – Task Timer

![O'Saurus Task Timer chronograph](Chronograph-2.png)

A simple multi-task timer with an analog chronograph face, a session log and CSV export. It is a single static page with no dependencies, no build step and no server. Everything stays in your browser.

## What's new

- **Minute markers on the dial.** Small numerals (05, 10 … 55) now sit between the hour numerals and the index ticks. Spacing is calculated at load so the tick, minute marker and hour numeral keep an even gap at every position. If the browser can't measure text, the default placement is used.
- **Task IDs.** Each task now has a short ID shown next to its name, in the task list and in the log totals. IDs are optional when adding a task, and they carry through to the CSV export.

## Features

### Tasks

- Add as many tasks as you like and run them at the same time.
- Per task: **Start / Pause / Resume**, **Rename**, **Reset** and **Remove**. Double-click a task name to rename it.
- **Pause all** stops every running task at once.
- Select a task to show its time on the chronograph and the digital readout.
- The running task's time appears in the browser tab title, so you can see it from other tabs.

### Task IDs

- Type an ID in the small field before the task name, or leave it blank and one is assigned automatically (`T1`, `T2`, `T3` …).
- IDs are upper-cased and limited to 12 characters: letters, numbers, `_` and `-`.
- Adding an ID that is already in the list just selects that task.
- Adding an ID that already has logged time starts a new task that **carries on from its previous total**. If you give it a new name, the name is updated on that ID's past log entries.
- Older data that used long random IDs is converted to short IDs automatically the first time it loads.

### Chronograph

- Analog face with hour, minute and second hands, hour numerals, minute markers and 60 index ticks.
- Digital `HH:MM:SS` readout underneath.
- With *reduced motion* turned on in your system settings, the second hand moves in whole-second steps instead of sweeping.

### Logs

- When you pause a task, you are asked whether to **Add to log** or **Skip** that session. If you start the task again without answering, the pending session is logged rather than lost.
- The log panel shows **total work per task** (as `HH:MM:SS` and decimal hours), an **All tasks** grand total, then the list of sessions with start/end time and running total for the task.
- Only the newest 500 log entries are kept. Per-task totals are stored separately, so older sessions dropping off never lowers a total.
- **Clear** wipes the log and also resets the per-task totals (you are asked to confirm).

### Export

**Export** downloads the log as `log-DDmonYY.txt` (for example `log-17dec26.txt`). The contents are CSV, so it opens in any spreadsheet.

| Column | Meaning |
| --- | --- |
| Start | Session start time |
| End | Session end time |
| ID | Task ID |
| Task | Task name |
| Type | `Session`, or the type of non-session entry |
| Duration | Length of the session |
| Total on task | Running total for that task |

A second block at the end lists **ID, Task, Total work** and **Hours** (decimal) for every task. Every field is quoted, and values starting with `=`, `+`, `-` or `@` are neutralised so spreadsheets don't run them as formulas.

## Usage

1. Open `index.html` in a browser, or host the file on any static web server or GitHub Pages.
2. Optionally enter an ID, enter a task name, then press **Add task**.
3. Press **Start**. Press **Pause** when you stop.
4. Choose **Add to log** to keep the session.
5. Press **Export** when you need the data in a spreadsheet.

Keyboard: tab to a task card and press Enter or Space to select it. In the rename box, Enter saves and Escape cancels.

## Data and privacy

- All data is saved in your browser's `localStorage` under the key `task-timer-v1`. Nothing is sent anywhere.
- Open tabs stay in sync with each other.
- Data is per browser and per device. Clearing site data removes it, so export first if you need a copy.

## Files

| File | Purpose |
| --- | --- |
| `index.html` | The whole app: markup, styles and script |
| `favicon.png` | Site icon, referenced from `index.html` |

## Browser support

Any current browser (Chrome, Edge, Firefox, Safari), desktop or mobile. The layout switches to a single column on narrow screens.
