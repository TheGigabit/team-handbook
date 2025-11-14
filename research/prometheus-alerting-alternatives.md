# Prometheus Alerting Alternatives

## Overview

This document explores various open-source and free alerting solutions that work with Prometheus metrics. If you find Grafana alerts confusing and complicated, there are simpler alternatives available.

## Table of Contents

1. [Prometheus Alertmanager (Native Solution)](#prometheus-alertmanager)
2. [Alternative Solutions](#alternative-solutions)
3. [Comparison Table](#comparison-table)
4. [Recommendations](#recommendations)

---

## Prometheus Alertmanager (Native Solution)

**Recommended: Start Here First**

[Alertmanager](https://prometheus.io/docs/alerting/latest/alertmanager/) is the official alerting solution designed specifically for Prometheus.

### Why Choose Alertmanager?

- **Simple and Native**: Built by the Prometheus team, seamlessly integrates
- **No Additional Database**: Works directly with Prometheus
- **Well Documented**: Extensive official documentation
- **Production Ready**: Battle-tested by thousands of companies

### How It Works

1. Define alert rules in Prometheus configuration
2. Prometheus evaluates rules and sends alerts to Alertmanager
3. Alertmanager handles deduplication, grouping, routing, and notifications

### Basic Setup

**Step 1: Define Alert Rules** (`prometheus-rules.yml`)

```yaml
groups:
  - name: system_alerts
    interval: 30s
    rules:
      # High CPU Usage Alert
      - alert: HighCPUUsage
        expr: 100 - (avg by(instance) (rate(node_cpu_seconds_total{mode="idle"}[5m])) * 100) > 80
        for: 5m
        labels:
          severity: warning
          team: infrastructure
        annotations:
          summary: "High CPU usage on {{ $labels.instance }}"
          description: "CPU usage is above 80% (current: {{ $value }}%)"

      # High Memory Usage Alert
      - alert: HighMemoryUsage
        expr: (node_memory_MemTotal_bytes - node_memory_MemAvailable_bytes) / node_memory_MemTotal_bytes * 100 > 85
        for: 5m
        labels:
          severity: warning
          team: infrastructure
        annotations:
          summary: "High memory usage on {{ $labels.instance }}"
          description: "Memory usage is above 85% (current: {{ $value }}%)"

      # Instance Down Alert
      - alert: InstanceDown
        expr: up == 0
        for: 1m
        labels:
          severity: critical
          team: infrastructure
        annotations:
          summary: "Instance {{ $labels.instance }} is down"
          description: "{{ $labels.job }} on {{ $labels.instance }} has been down for more than 1 minute"
```

**Step 2: Configure Prometheus** (`prometheus.yml`)

```yaml
# Load alert rules
rule_files:
  - 'prometheus-rules.yml'

# Point to Alertmanager
alerting:
  alertmanagers:
    - static_configs:
        - targets:
            - 'localhost:9093'  # Alertmanager address
```

**Step 3: Configure Alertmanager** (`alertmanager.yml`)

```yaml
global:
  # Default notification settings
  resolve_timeout: 5m

  # Slack configuration (example)
  slack_api_url: 'https://hooks.slack.com/services/YOUR/WEBHOOK/URL'

# Templates for notifications
templates:
  - '/etc/alertmanager/templates/*.tmpl'

# Route alerts to different receivers
route:
  # Default receiver
  receiver: 'team-slack'

  # Group alerts by these labels
  group_by: ['alertname', 'cluster', 'service']

  # Wait before sending notification (allows grouping)
  group_wait: 10s

  # Wait before sending notification about new alerts in the same group
  group_interval: 10s

  # Wait before sending notification again
  repeat_interval: 3h

  # Child routes for specific alert types
  routes:
    - match:
        severity: critical
      receiver: 'team-pagerduty'
      continue: true  # Also send to default receiver

    - match:
        severity: warning
      receiver: 'team-slack'

# Notification receivers
receivers:
  - name: 'team-slack'
    slack_configs:
      - channel: '#alerts'
        title: '{{ .GroupLabels.alertname }}'
        text: '{{ range .Alerts }}{{ .Annotations.description }}{{ end }}'
        send_resolved: true

  - name: 'team-pagerduty'
    pagerduty_configs:
      - service_key: 'YOUR_PAGERDUTY_KEY'

  - name: 'team-email'
    email_configs:
      - to: 'team@example.com'
        from: 'alertmanager@example.com'
        smarthost: 'smtp.gmail.com:587'
        auth_username: 'your-email@gmail.com'
        auth_password: 'your-app-password'

# Inhibition rules (suppress certain alerts when others fire)
inhibit_rules:
  - source_match:
      severity: 'critical'
    target_match:
      severity: 'warning'
    equal: ['alertname', 'instance']
```

**Step 4: Run Alertmanager**

```bash
# Using Docker
docker run -d \
  -p 9093:9093 \
  -v /path/to/alertmanager.yml:/etc/alertmanager/alertmanager.yml \
  prom/alertmanager:latest

# Or download binary
wget https://github.com/prometheus/alertmanager/releases/download/v0.26.0/alertmanager-0.26.0.linux-amd64.tar.gz
tar xvfz alertmanager-0.26.0.linux-amd64.tar.gz
cd alertmanager-0.26.0.linux-amd64
./alertmanager --config.file=alertmanager.yml
```

### Supported Notification Channels

- Email (SMTP)
- Slack
- PagerDuty
- Webhook (custom integrations)
- Discord
- Microsoft Teams
- Telegram
- OpsGenie
- VictorOps
- WeChat
- Pushover

### Pros & Cons

**Pros:**
- ✅ Specifically designed for Prometheus
- ✅ Simple YAML configuration
- ✅ Built-in deduplication and grouping
- ✅ No additional database required
- ✅ Lightweight and fast
- ✅ Great documentation

**Cons:**
- ❌ UI is basic (but functional)
- ❌ Limited visualization of alert history
- ❌ Configuration can be verbose for complex routing

---

## Alternative Solutions

### 1. **Alerta** - Modern Alert Management

[GitHub](https://github.com/alerta/alerta) | [Docs](https://docs.alerta.io/)

A modern, user-friendly alert management system with a better UI than Alertmanager.

**Features:**
- Beautiful web UI with dashboard
- Alert history and search
- Multiple integrations (Prometheus, Grafana, Nagios, etc.)
- RESTful API
- User authentication and RBAC
- Alert correlation and de-duplication

**Setup Complexity:** ⭐⭐ (Medium - requires database)

**Best For:** Teams who want a better UI and alert history tracking

**Quick Start:**

```bash
# Using Docker Compose
version: '3'
services:
  alerta:
    image: alerta/alerta-web:latest
    ports:
      - "8080:8080"
    environment:
      - DATABASE_URL=postgresql://postgres:postgres@db:5432/alerta
      - AUTH_REQUIRED=False
    depends_on:
      - db

  db:
    image: postgres:13
    environment:
      POSTGRES_DB: alerta
      POSTGRES_USER: postgres
      POSTGRES_PASSWORD: postgres
```

**Integration with Prometheus:**

Configure Alertmanager to send to Alerta webhook:

```yaml
receivers:
  - name: 'alerta'
    webhook_configs:
      - url: 'http://localhost:8080/api/webhooks/prometheus'
        send_resolved: true
```

---

### 2. **Bosun** - Advanced Alert Management

[GitHub](https://github.com/bosun-monitor/bosun) | [Docs](https://bosun.org/)

An advanced monitoring and alerting system by Stack Exchange with powerful expression language.

**Features:**
- Own expression language (more flexible than PromQL for some cases)
- Built-in testing framework for alerts
- Better alert debugging
- Can use Prometheus as data source

**Setup Complexity:** ⭐⭐⭐ (Complex - steeper learning curve)

**Best For:** Large teams with complex alerting requirements

**Note:** More powerful but also more complex than Alertmanager. Only consider if you have specific needs not met by simpler solutions.

---

### 3. **ElastAlert 2** - If You Also Use Elasticsearch

[GitHub](https://github.com/jertel/elastalert2)

**Features:**
- Query Elasticsearch or Prometheus
- Flexible alert rules
- Multiple notification types

**Setup Complexity:** ⭐⭐⭐ (Requires Elasticsearch)

**Best For:** Teams already using ELK stack

**Note:** Overkill if you're only using Prometheus. Only consider if you have both Elasticsearch and Prometheus.

---

### 4. **Cabot** - Simple Self-Hosted Status Monitoring

[GitHub](https://github.com/arachnys/cabot)

**Features:**
- Simple status page
- PagerDuty, Slack, email notifications
- Can check HTTP endpoints and metrics

**Setup Complexity:** ⭐⭐ (Medium)

**Best For:** Small teams wanting simple uptime monitoring

**Note:** Less feature-rich than other options. Development seems slower.

---

### 5. **Prometheus + Simple Webhook Receivers**

Build your own simple alerting with webhook receivers.

**Example: Python Flask Webhook Receiver**

```python
from flask import Flask, request
import requests

app = Flask(__name__)

@app.route('/webhook', methods=['POST'])
def webhook():
    data = request.json

    for alert in data.get('alerts', []):
        if alert['status'] == 'firing':
            send_to_slack(alert)

    return 'OK', 200

def send_to_slack(alert):
    webhook_url = 'YOUR_SLACK_WEBHOOK_URL'
    message = {
        'text': f"🚨 *{alert['labels']['alertname']}*\n{alert['annotations']['description']}"
    }
    requests.post(webhook_url, json=message)

if __name__ == '__main__':
    app.run(port=5001)
```

**Configure Alertmanager:**

```yaml
receivers:
  - name: 'custom-webhook'
    webhook_configs:
      - url: 'http://localhost:5001/webhook'
```

**Setup Complexity:** ⭐ (Very Simple)

**Best For:** Developers who want full control and minimal dependencies

---

### 6. **Karma** - Alertmanager Dashboard

[GitHub](https://github.com/prymitive/karma)

Not a replacement for Alertmanager, but a much better UI for it!

**Features:**
- Modern, responsive web UI
- Multiple Alertmanager instances support
- Advanced filtering and grouping
- Alert annotations and comments
- Dark mode

**Setup Complexity:** ⭐ (Very Simple - just a frontend)

**Quick Start:**

```bash
docker run -d \
  -p 8080:8080 \
  -e ALERTMANAGER_URI=http://alertmanager:9093 \
  ghcr.io/prymitive/karma:latest
```

**Best For:** Teams using Alertmanager but wanting a better UI

---

## Comparison Table

| Solution | Complexity | UI Quality | Alert History | Database Required | Best For |
|----------|-----------|-----------|---------------|-------------------|----------|
| **Prometheus Alertmanager** | ⭐ Simple | Basic | Limited | ❌ No | Most teams, simple setup |
| **Alertmanager + Karma** | ⭐ Simple | Excellent | Limited | ❌ No | Better UI, still simple |
| **Alerta** | ⭐⭐ Medium | Excellent | Yes | ✅ Postgres/MongoDB | Teams wanting alert history |
| **Bosun** | ⭐⭐⭐ Complex | Good | Yes | ✅ Redis/OpenTSDB | Complex requirements |
| **Custom Webhook** | ⭐ Very Simple | N/A | DIY | Optional | Developers, full control |
| **Grafana Alerting** | ⭐⭐⭐ Complex | Good | Yes | ✅ (Grafana DB) | If already using Grafana |

---

## Recommendations

### For Most Teams: **Prometheus Alertmanager**

Start with the native solution. It's:
- ✅ Simpler than Grafana alerting
- ✅ No additional database needed
- ✅ Well-documented with tons of examples
- ✅ Battle-tested in production

**When you outgrow it**, add **Karma** for a better UI (5-minute setup!).

### If You Need Better UI + History: **Alerta**

If Alertmanager's basic UI isn't enough and you want:
- Historical alert tracking
- Better visualization
- Alert search and filtering

Then **Alerta** is your best bet. It's more setup than Alertmanager but still much simpler than Grafana alerting.

### For Small Projects: **Custom Webhook Receiver**

If you just want alerts in Slack/Discord/Email and don't need complex routing:
- Write a simple webhook receiver (50 lines of Python/Node.js)
- Point Alertmanager webhook to it
- Keep it simple!

### What About Grafana Alerting?

**Use Grafana alerting when:**
- You're already heavily invested in Grafana
- You want alerts based on Grafana dashboard queries
- You need to alert on multiple data sources (not just Prometheus)

**Avoid Grafana alerting when:**
- You're just starting with alerting (too complex)
- You only use Prometheus (Alertmanager is simpler)
- You want quick setup (Alertmanager is faster)

---

## Sample Architecture

### Recommended Simple Setup

```
┌─────────────┐
│ Prometheus  │ ──(scrapes)──> Your Services
│             │
│ Alert Rules │
└──────┬──────┘
       │ (sends alerts)
       ▼
┌──────────────┐       ┌────────────┐
│ Alertmanager │◄──────│ Karma UI   │ (optional, better UI)
│              │       │ (port 8080)│
└──────┬───────┘       └────────────┘
       │
       ├──> Slack
       ├──> Email
       └──> PagerDuty
```

### If You Need History

```
┌─────────────┐
│ Prometheus  │ ──(scrapes)──> Your Services
└──────┬──────┘
       │ (sends alerts)
       ▼
┌──────────────┐
│ Alertmanager │
└──────┬───────┘
       │ (forwards via webhook)
       ▼
┌──────────────┐
│   Alerta     │ ──(stores)──> PostgreSQL
│   (Web UI)   │
└──────┬───────┘
       │
       ├──> Slack
       ├──> Email
       └──> PagerDuty
```

---

## Getting Started Checklist

- [ ] Install Prometheus (if not already done)
- [ ] Create alert rules file (`prometheus-rules.yml`)
- [ ] Configure Prometheus to load alert rules
- [ ] Install Alertmanager
- [ ] Configure Alertmanager with notification receivers
- [ ] Test alerts with simple rule (e.g., `up == 0`)
- [ ] **Optional:** Install Karma for better UI
- [ ] **Optional:** Set up Alerta for alert history

---

## Additional Resources

### Official Documentation
- [Prometheus Alerting Overview](https://prometheus.io/docs/alerting/latest/overview/)
- [Alertmanager Configuration](https://prometheus.io/docs/alerting/latest/configuration/)
- [Alert Rule Examples](https://awesome-prometheus-alerts.grep.to/rules.html)

### Tools
- [Prometheus Alert Rule Generator](https://prometheus.io/docs/prometheus/latest/configuration/alerting_rules/)
- [Alert Rule Testing Tool](https://github.com/cloudflare/pint)
- [Alertmanager Config Validator](https://www.robustperception.io/validating-your-alertmanager-configuration)

### Community Alert Rules
- [Awesome Prometheus Alerts](https://awesome-prometheus-alerts.grep.to/) - Ready-to-use alert rules
- [Prometheus Community Rules](https://github.com/samber/awesome-prometheus-alerts)

---

## Conclusion

**TL;DR:**
1. **Start with Prometheus Alertmanager** - it's simpler than Grafana alerting
2. **Add Karma** if you want a prettier UI (optional, 5-min setup)
3. **Upgrade to Alerta** only if you need alert history and search
4. **Avoid Grafana alerting** unless you have specific needs for it

The native Prometheus alerting stack (Prometheus + Alertmanager) is simpler, more focused, and easier to configure than Grafana alerting for most use cases.
