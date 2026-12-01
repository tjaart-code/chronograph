# Chronograph

![Chronograph](Chronograph.png)

**A single-file task timer with an analog chronograph face, by O'Saurus.**

Add tasks, run as many timers as you like, and watch the selected task's elapsed time sweep across a hand-drawn SVG watch dial. Decide which sessions deserve a spot in your log, then export the lot as a text file. Everything runs in your browser. There is no build step, no dependencies, and no server.

![Chronograph showing three tasks, the analog dial, and the session log](screenshot.png)

## Features

- **Multiple timers** - start and pause any number of tasks independently; several can run at the same time
- **Analog + digital display** - the dial shows hours, minutes, and a sweeping seconds hand for the selected task, with a matching `HH:MM:SS` readout underneath
- **Opt-in session logging** - when you pause a task, you're asked whether to add that session to the log or skip it
- **Per-task totals** - the log panel sums your logged work per task (in `HH:MM:SS` and decimal hours) plus an "All tasks" grand total
- **Task management** - rename (double-click the name or use **Rename**), reset, and remove tasks; **Pause all** stops everything at once
- **Export** - download your log as a tab-separated `task-timer-log.txt`, including totals per task
- **Persistent** - tasks, logs, and your selection are saved to `localStorage`, so a refresh or restart won't lose your timers
- **Multi-tab sync** - changes made in one tab show up in any other open tab
- **Accessible and responsive** - keyboard navigation (`Enter` / `Space` to select, `Enter` / `Esc` when renaming), visible focus states, ARIA labels, reduced-motion support, and a layout that collapses to a single column on narrow screens

## Usage

No installation needed. Either:

1. Clone the repo and open `index.html` in any modern browser:

   ```bash
   git clone https://github.com/<your-username>/<repo-name>.git
   cd <repo-name>
   xdg-open index.html   # or just double-click the file
   ```

2. Or drop `index.html` into any web server's document root (Apache, Nginx, a local `/var/www/html/`, GitHub Pages, etc.).

### Quick start

1. Type a task name and click **Add task**.
2. Click **Start** to begin timing. Click **Pause** when you're done.
3. Choose **Add to log** to record the session, or **Skip** to discard it.
4. Select a task card to show its time on the chronograph.
5. Use **Export** in the Logs panel to download your history.

## Data and privacy

All data stays in your browser under the `localStorage` key `task-timer-v1`. Nothing is sent anywhere. Clearing your browser's site data will erase your tasks and logs, so use **Export** if you want a backup.

The log keeps the most recent 500 entries.

## Browser support

Any current evergreen browser (Chrome, Edge, Firefox, Safari). The page uses plain HTML, CSS, and vanilla JavaScript.

## Project structure

```
.
├── index.html       # the entire app: markup, styles, and script
├── chronograph.png  # header image used in this README
├── screenshot.png   # app screenshot used in this README
├── LICENSE
└── README.md
```

## License

Released under the [MIT License](LICENSE). Copyright (c) 2026 O'Saurus.
