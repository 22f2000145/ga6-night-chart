# GA6 Night Chart — unattended watcher

Polls the GA6 "The chart without a CSV" question (`q-night-chart-server`) every
30 seconds from GitHub Actions, so it runs even when the laptop is off.

When a chart window opens it:
1. opens `/questionData` in headless Chromium (Playwright),
2. dumps chart-library data, SVG/DOM nodes, hover tooltips and JSON responses,
3. extracts the exact revenue per date code,
4. writes `report.json` (+ `extract.txt`, `README.md`), commits and pushes,
5. submits the commit permalink to the GA6 grader.

## 30-second check

The status endpoint is polled **every 30 seconds** (`CHECK_SECONDS=30`, `time.sleep(30)`).
Each job loops for ~5h55m and the schedule starts a new job every 5 hours, so a run is
always active — the 30-second check never stops, even across GitHub's cron delays.

## Live dashboard + log

Public page: **https://22f2000145.github.io/ga6-night-chart/**

It shows the current status (idle / chart open / done), the last check time, the
score, and a **View log** button that loads `logs.txt` — every line the watcher
wrote, including all 30-second checks. The agent commits `logs.txt` and
`status.json` about every 7–8 minutes (token and emails are redacted).

## Secrets

- `GA6_QUERY` — the query string from the **Open your chart** link, i.e.
  `email=...&quizSign=...&questionId=q-night-chart-server` (URL-encoded).

Never commit the token. It lives only in the repo's Actions secrets.

## Manual run

Actions → **watch-ga6-chart** → **Run workflow**. Set `DRY_RUN=1` locally to test
extraction without committing or submitting.
