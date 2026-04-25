# sprint-velocity-viz

Lightweight sprint velocity and capacity dashboard for Agile delivery teams.

## Overview

`sprint-velocity-viz` generates interactive charts for sprint velocity, story point completion rate, and team capacity utilization. Reads data from Jira CSV exports or directly via the Jira REST API. Built for SDMs and Scrum Masters who need a quick visual without buying yet another tool.

## Features

- 📈 Sprint velocity trend (last N sprints)
- 📦 Committed vs completed story points per sprint
- 👥 Per-member capacity and contribution breakdown
- 🔮 Velocity-based forecast for upcoming sprints
- 📤 Export charts as PNG or interactive HTML

## Tech Stack

- **Language:** Python 3.10+
- **Visualization:** Plotly
- **Data:** Jira REST API v3 or CSV export
- **Output:** Interactive HTML dashboard or static PNG

## Getting Started

```bash
git clone https://github.com/penagomezluis0-sudo/sprint-velocity-viz.git
cd sprint-velocity-viz
pip install -r requirements.txt
```

### Option A — Use Jira API

Configure `config.yaml`:

```yaml
jira:
  base_url: https://yourcompany.atlassian.net
  email: your@email.com
  api_token: your_token_here
  project_key: TMS
  board_id: 42
  sprints_to_display: 8
```

Run:

```bash
python viz.py --source api
```

### Option B — Use CSV Export

Export your Jira board data and run:

```bash
python viz.py --source csv --file data/jira_export.csv
```

## Sample Output

The dashboard includes:

1. **Velocity Trend** — bar chart of completed points per sprint with rolling average line
2. **Commitment Accuracy** — committed vs delivered ratio per sprint
3. **Team Breakdown** — stacked bar showing individual contributions per sprint
4. **Forecast** — projected completion for next 3 sprints based on average velocity

## Roadmap

- [ ] Burndown chart view
- [ ] Multi-team comparison view
- [ ] Auto-refresh on a schedule with email delivery

## License

MIT
