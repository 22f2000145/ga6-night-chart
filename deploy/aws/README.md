# AWS primary watcher (systemd)

Since 2026-12-13 the primary watcher runs on an AWS EC2 instance (t3.micro, Ubuntu) as the
systemd unit `ga6-watch`. GitHub Actions is the standby: it only polls when `status.json`
(`"host": "aws"`) is more than 15 min old. GitHub cron never fired on this repo, so the
always-on server is what guarantees the 30 s coverage.

| File | Where it goes |
|---|---|
| `ga6-watch.service` | `/etc/systemd/system/ga6-watch.service` |
| `ga6-night-chart.env.example` | `~/ga6-night-chart.env` (mode 600, real values) |
| `ga6-set-link.sh` | your laptop: pushes a fresh chart link to the server and restarts the unit |

## Install

```bash
git clone https://github.com/22f2000145/ga6-night-chart.git ~/ga6-night-chart
cd ~/ga6-night-chart
python3 -m venv .venv && .venv/bin/pip install playwright
.venv/bin/playwright install --with-deps chromium
cp deploy/aws/ga6-night-chart.env.example ~/ga6-night-chart.env && chmod 600 ~/ga6-night-chart.env  # fill it in
sudo cp deploy/aws/ga6-watch.service /etc/systemd/system/
sudo systemctl daemon-reload && sudo systemctl enable --now ga6-watch
```

The unit polls until 21 Dec 2026 00:30 IST (GA6 closes 20 Dec 23:59:59 IST) and then exits
cleanly and stays stopped. `MemoryMax=700M` + `OOMScoreAdjust=500` keep the other service on
the same box alive if Chromium spikes.

## Operate

```bash
systemctl status ga6-watch
tail -f ~/ga6-night-chart.out
sudo systemctl restart ga6-watch
GA6_HOST=ubuntu@<server-ip> GA6_KEY=~/.ssh/<key>.pem ./deploy/aws/ga6-set-link.sh   # new chart link (hidden input)
```

Kill switch: set `control.json` to `{"paused": true}` (dashboard button or GitHub edit);
both the AWS and Actions watchers read it.
