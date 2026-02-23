# 👁️ Toggle — The Context Layer for OpenClaw

**Your agent knows what you actually worked on — not just what you told it.**

Toggle tracks your browser activity in the background — which sites, which projects, how long, how focused — then your agent turns that into daily digests, stale project nudges, focus alerts, and workflow automations. All without prompting.

[![ClawHub](https://img.shields.io/badge/ClawHub-toggle-blue)](https://clawhub.ai/aleksandar-jive/toggle)
[![Python](https://img.shields.io/badge/python-3.8+-yellow)](https://python.org)
[![License](https://img.shields.io/badge/license-MIT-green)](#license)

---

## What it does

Toggle gives your OpenClaw agent a memory of your real work. While you browse, ToggleX captures your sessions. The skill fetches that data and the agent does the rest.

| Feature | Description |
|---------|-------------|
| **Hourly sync** | Your agent always has fresh context about what you're doing |
| **Daily digest** | Your entire day summarized in 3 lines — delivered automatically |
| **Stale project nudges** | Forgot about something? Your agent won't |
| **Focus alerts** | Detects when you're scattered and offers to help you lock in |
| **Pattern detection** | Spots repeated workflows and proposes automations |
| **Predictions** | After ~7 days, anticipates your next task, prep meetings, and suggests break points |

---

## Install & Initialize

### 1. Install

```bash
clawhub install aleksandar-jive/toggle
```

### 2. Get your API key

Sign up and grab your key at **[x.toggle.pro/new/clawbot-integration](https://x.toggle.pro/new/clawbot-integration)**

Add it to your OpenClaw config:

```json
{
  "skills": {
    "entries": {
      "toggle": {
        "apiKey": "your_key_here"
      }
    }
  }
}
```

Or export it directly:

```bash
export TOGGLE_API_KEY=your_key_here
```

### 3. Initialize

Just say to your agent:

> **"Check my Toggle data"**

The skill handles the rest — confirms your API key, sets up hourly sync and the daily digest cron, and asks for your timezone. That's it. Everything else activates automatically.

---

## How it works

```
Browser activity → ToggleX captures sessions → Skill fetches via API → Agent analyzes & acts
```

The Python script (`scripts/toggle.py`) fetches raw JSON from the ToggleX API. All intelligence — summarization, pattern detection, nudges, predictions — comes from your OpenClaw agent interpreting that data.

### Data you get per session

- **Project & task** — what you were working on and the goal
- **Duration** — how long, down to the second
- **Focus score** — 0–100, how deep vs. scattered
- **Domains** — which sites you were on
- **Context switches** — how often you bounced between projects
- **Follow-up prompts** — AI-generated next steps tied to your work

---

## Proactive behaviors

These run automatically once initialized — no prompting needed.

### 📊 Daily Digest
> Your day: 5.2h across 4 sessions. Deepest focus on auth migration (2.1h, 94 focus). Stripe webhooks still open — you were 80% through. Context switches down to 3 from 6 yesterday.

### 🔔 Stale Project Nudges
> You haven't touched "Landing Page Deploy" in 3 days. Last session: 1.5h on responsive layout. Want me to pull up where you left off?

### 🎯 Focus Alerts
> You've switched between 5 different things in the last 25 minutes (focus score: 22). Want me to help you lock in?

### 🔄 Pattern Detection
> I noticed you check GitHub PR comments, then update Notion, then post in Slack — 4 times this week, ~12 min each. Want me to automate that pipeline?

### 🔮 Predictions *(after ~7 days)*
> It's Tuesday 10 AM — you usually start with PR reviews around now. Want me to pull up open PRs?

---

## Project structure

```
toggle-openclaw-skill/
├── SKILL.md              # Skill definition + agent instructions
├── scripts/
│   └── toggle.py         # Fetches data from ToggleX API
└── README.md
```

---

## Requirements

- **Python 3.8+**
- **OpenClaw** with cron support
- **ToggleX account** + API key ([get one here](https://x.toggle.pro/new/clawbot-integration))

---

## Configuration

All preferences live in `state.yaml` (auto-created on first run):

| Setting | Default | What it controls |
|---------|---------|-----------------|
| `digest_time` | `18:00` | When the daily digest fires |
| `nudge_stale_hours` | `48` | Hours before a project is considered stale |
| `focus_alert_threshold` | `30` | Focus score below this triggers an alert |
| `pattern_detection_days` | `7` | Days of history to scan for patterns |
| `prediction_min_days` | `5` | Days of data before predictions activate |
| `timezone` | — | Your local timezone (asked on first run) |

---

## Links

- **ClawHub:** [clawhub.ai/aleksandar-jive/toggle](https://clawhub.ai/aleksandar-jive/toggle)
- **ToggleX:** [x.toggle.pro](https://x.toggle.pro)
- **API key setup:** [x.toggle.pro/new/clawbot-integration](https://x.toggle.pro/new/clawbot-integration)

---

## License

MIT
