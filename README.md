# Lab Control Panel UI — Skeleton

This is a stripped-down skeleton of a local lab control panel: a static HTML/JS
hint-tab UI (`lab-ui/index.html`) plus a Python standard-library backend
(`lab-ui/server.py`) that can start, check, stop, and clean up per-day lab
environments via shell scripts.

No lab content, no curriculum, and no credentials are included. Every mission
in `lab-ui/index.html` is a placeholder, and every `setup_day*.sh` /
`stop_day*.sh` / `check_day*.sh` / `cleanup_day*.sh` / `reset.sh` script at the
repo root just prints a message — replace them with real lab bootstrap logic.

## Structure

- `lab-ui/index.html` — the hint-tab UI. `DAY1_MISSIONS` through
  `DAY5B_MISSIONS` each hold one placeholder mission object
  (`title`, `story`, `tiers: { expert, familiar, beginner, solution, doc }`).
  `LAB_DAYS` wires those arrays into the day-switcher tabs.
- `lab-ui/server.py` — the control panel backend. `DAYS` configures each day's
  docker-compose paths and tag; `SCRIPTS` maps action/day to a script filename
  at the repo root.
- `setup_day1.sh` ... `cleanup_day5.sh`, `reset.sh` — placeholder lifecycle
  scripts, one set per day.
- `start-ui.sh` / `start-ui.command` / `Start Learning Week.app` — launcher
  chain. The `.app` hands off to the `.command`, which runs `start-ui.sh`,
  which starts `lab-ui/server.py` and opens a browser tab.

## Run it

```bash
./start-ui.sh
```

or double-click `Start Learning Week.app`.
