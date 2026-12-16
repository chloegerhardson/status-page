# AICR status

A static status page for the AICR cluster. People publish the note, the next maintenance window, and the service states in `status.json`. GitHub Actions rebuilds the page and GitHub Pages serves it.

The page shows the next maintenance window. Maintenance schedule opens the next window and the two before it. Adding a newer window drops the oldest. A service inside a published maintenance window shows Maintenance while that window is open.

`status.json` currently holds a sample incident so the manual update is visible. Replace it before treating the page as live.

## How a build works

`status.json` is the source. `template.html` is the layout. `generate.py` reads both and writes `public/index.html`.

`update_status.py` only edits `status.json`. The page people see changes after that file is committed and pushed to `main`. The Deploy Status Page workflow checks out the repo, installs Jinja2, runs `generate.py`, and GitHub Pages serves `public/`.

## Update the page

Updates are manual. The service ids are `storage`, `login`, `ondemand`, `slurm`, `rtx`, and `b200`.

1. Start from the latest `main`.

```bash
git checkout main
git pull
```

2. From the repo directory, run the command that matches the change.

Change a row and leave the note alone:

```bash
python3 update_status.py set slurm degraded
```

Post the note users see. `--state` also sets those rows. Use `degraded` or `down`.

```bash
python3 update_status.py note "Job scheduling is slower than normal. We are investigating." \
  --title "Slow job scheduling" --services slurm --state degraded
```

Publish a maintenance window. The page keeps that window and the two before it. A service inside an open window shows Maintenance.

```bash
python3 update_status.py maintenance "Storage maintenance" \
  --start "2026-11-18T09:00:00-05:00" --end "2026-11-18T13:00:00-05:00" \
  --services storage,slurm \
  --text "Home, project, and scratch will be unavailable."
```

Return one service to operational. Other services on the open note stay as they are.

```bash
python3 update_status.py resolve slurm "Slurm scheduling is back to normal."
```

3. Preview the page, then commit `status.json` and push to `main`. The Deploy Status Page workflow rebuilds `public/index.html` and publishes it. The script also rewrites `public/index.html` locally for the preview.

## Preview locally

```bash
python3 generate.py
python3 -m http.server 8080 -d public
```

## States

The page shows this legend beside the grid. Hovering a status, or the banner, shows the same sentence.

| State | Meaning |
|---|---|
| operational | A user can do the normal work of that service |
| degraded | A user can still do some of that work, with reduced capacity or impaired behavior |
| down | A user cannot do that work |
| maintenance | The service is inside a published maintenance window |

The banner is the worst state currently in effect: down, then degraded, then maintenance, then operational.
