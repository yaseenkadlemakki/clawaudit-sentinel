# ClawAudit Sentinel v1

> Real-time security monitoring and policy enforcement for OpenClaw deployments.

[![CI](https://github.com/yaseenkadlemakki/clawaudit-sentinel/actions/workflows/ci.yml/badge.svg)](https://github.com/yaseenkadlemakki/clawaudit-sentinel/actions)

## What is ClawAudit Sentinel?

ClawAudit Sentinel is a security monitoring daemon that continuously watches your OpenClaw installation for:

- **Configuration drift** — detects when your `openclaw.json` changes from a known-good baseline
- **Credential exposure** — scans skills, logs, and config for leaked API keys and secrets
- **Skill security** — analyzes skill files for shell injection risks and trust scoring
- **Runaway agents** — detects sessions with abnormal tool call rates
- **Unauthorized cron jobs** — alerts on new cron entries not in baseline
- **Policy enforcement** — ALLOW / WARN / ALERT / BLOCK decisions on all events

## Architecture

```
clawaudit-sentinel/
├── sentinel/
│   ├── main.py              ← CLI (typer + rich)
│   ├── collector/           ← Data collection layer
│   │   ├── config_collector    Poll gateway config, detect drift
│   │   ├── skill_collector     Watch skill dirs with watchdog
│   │   ├── log_collector       Tail log files for suspicious patterns
│   │   ├── session_collector   Monitor tool call rates
│   │   └── cron_collector      Detect unauthorized cron jobs
│   ├── analyzer/            ← Security analysis layer
│   │   ├── skill_analyzer      Trust scoring + injection detection
│   │   ├── secret_scanner      Credential pattern matching
│   │   ├── injection_detector  Shell/prompt injection detection
│   │   └── config_auditor      43-check config audit suite
│   ├── policy/              ← Policy engine
│   │   ├── engine              Evaluate events → ALLOW/WARN/ALERT/BLOCK
│   │   ├── loader              Hot-reload YAML policies
│   │   └── actions             Action handlers
│   ├── alerts/              ← Alert routing
│   │   ├── engine              Dedup + route to channels
│   │   ├── formatters          Message formatting
│   │   └── channels/           openclaw / webhook / file
│   ├── reporter/            ← Report generation
│   │   ├── compliance          Full audit report
│   │   ├── delta               New vs resolved findings
│   │   └── renderer            Markdown + JSON output
│   └── api/                 ← FastAPI REST (Phase 2)
│       └── routes/             findings / policies / skills / alerts
├── policies/
│   └── default.yaml         ← 10 default security policies
└── tests/
    ├── unit/                ← Unit tests per module
    └── integration/         ← Pipeline integration tests
```

## Installation

```bash
# Clone and install
git clone https://github.com/yaseenkadlemakki/clawaudit-sentinel
cd clawaudit-sentinel
pip install -e .

# Verify
sentinel --help
```

## Configuration

Create `~/.openclaw/sentinel/sentinel.yaml`:

```yaml
openclaw:
  gateway_url: "http://localhost:18789"
  gateway_token: "${OPENCLAW_GATEWAY_TOKEN}"
  skills_dir: "/opt/homebrew/lib/node_modules/openclaw/skills"
  config_file: "~/.openclaw/openclaw.json"

sentinel:
  scan_interval_seconds: 60
  findings_file: "~/.openclaw/sentinel/findings.jsonl"
  baseline_file: "~/.openclaw/sentinel/baseline.json"

alerts:
  enabled: true
  dedup_window_seconds: 300
  channels:
    openclaw:
      enabled: true
      delivery_channel: "discord"
      delivery_target: "channel:YOUR_CHANNEL_ID"
    file:
      enabled: true
      path: "~/.openclaw/sentinel/alerts.jsonl"
```

Set your token:
```bash
export OPENCLAW_GATEWAY_TOKEN=your-token-here
```

## CLI Usage

### Run a one-shot audit

```bash
sentinel audit
sentinel audit --format json --output report.json
```

### Start continuous monitoring

```bash
sentinel watch
sentinel watch --interval 30
```

### Analyze skills

```bash
# List all skills with trust scores
sentinel skills

# Inspect a specific skill
sentinel skills --name weather
```

### Manage policies

```bash
sentinel policies --list
sentinel policies --validate
```

### View alerts

```bash
sentinel alerts
sentinel alerts --last 50
```

### Manage baseline

```bash
# Create baseline from current config
sentinel baseline --create

# Show diff from baseline
sentinel baseline --diff
```

### Generate compliance report

```bash
sentinel report
sentinel report --format json --output compliance.json
```

## Policy Authoring Guide

Policies live in `~/.openclaw/sentinel/policies/*.yaml` (or `policies/` in this repo).

### Policy YAML Schema

```yaml
name: my-policies
version: "1.0"
description: "Custom security policies"

rules:
  - id: MY-001
    domain: config          # config / skills / secrets / runtime / supply_chain
    check: "some.key.path"  # what to check (dot-notation for config, field name for events)
    condition: equals       # equals / not_equals / contains / not_contains / gt / gte / in / not_in
    value: "bad_value"      # value to match
    severity: HIGH          # CRITICAL / HIGH / MEDIUM / LOW / INFO
    action: alert           # allow / warn / alert / block
    auto_remediate: false   # v2 feature
    message: "Human-readable explanation"
```

### Conditions

| Condition | Behavior |
|-----------|----------|
| `equals` | Exact match |
| `not_equals` | Does not match |
| `contains` | Value contains string |
| `not_contains` | Value does not contain string |
| `gt` | Greater than (numeric) |
| `gte` | Greater than or equal (numeric) |
| `in` | Value in comma-separated list |
| `not_in` | Value not in comma-separated list |

### Default Policies (POL-001 to POL-010)

| ID | Description |
|----|-------------|
| POL-001 | discord.groupPolicy must be `allowlist` |
| POL-002 | telegram.groupPolicy must be `allowlist` |
| POL-003 | gateway.bind must be loopback |
| POL-004 | gateway.auth.mode must be token or oauth |
| POL-005 | No credentials in config values |
| POL-006 | No `--yolo` in skill bodies without gate |
| POL-007 | Tool calls per minute < 30 |
| POL-008 | No unauthorized cron jobs |
| POL-009 | Unknown skills trigger review |
| POL-010 | Config hash matches baseline |

## Alert Configuration

Alerts are delivered to configured channels with automatic deduplication.

### Alert Format

```
🔴 [SENTINEL] CRITICAL — discord.groupPolicy regression
━━━━━━━━━━━━━━━━━━━━━━━━━━━━
Check: CONF-01 / Policy: POL-001
Finding: groupPolicy=open
Location: ~/.openclaw/openclaw.json → channels.discord.groupPolicy
Time: 2026-03-06T15:12:29Z
Remediation: Set channels.discord.groupPolicy to 'allowlist' in openclaw.json
━━━━━━━━━━━━━━━━━━━━━━━━━━━━
Run: `sentinel audit --fix` to remediate
```

### Channels

- **openclaw** — Delivers via OpenClaw gateway to Discord/Telegram
- **file** — Appends to JSONL file at configured path
- **webhook** — Generic HTTP POST (configure in code)

## Phase 2 Preview — Dashboard

Phase 2 will add a web dashboard with:

- Real-time findings feed
- Interactive policy editor
- Skill trust score explorer
- Alert acknowledgment workflow
- Historical trend charts
- REST API (`GET /findings`, `GET /skills`, etc.)

The FastAPI application skeleton is already in `sentinel/api/` — enable it with:

```yaml
api:
  enabled: true
  port: 18790
```

## Development

```bash
pip install -e ".[dev]"
pytest tests/ --cov=sentinel
ruff check sentinel/
mypy sentinel/ --ignore-missing-imports
```

## License

MIT
