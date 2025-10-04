# 🔍 Prometheus, Blackbox Exporter, and Alertmanager with Telegram Notifications

This setup monitors application endpoints (usually Docker services) using **Prometheus** and **Blackbox Exporter**, and sends real-time alerts to **Telegram** when endpoints go down or recover.

---

## 🧩 Components

- **Prometheus** — Scrapes and evaluates metrics.
- **Blackbox Exporter** — Probes HTTP endpoints for availability.
- **Alertmanager** — Handles alert routing and sends notifications.
- **Telegram Bot** — Sends alert notifications directly to your Telegram chat.

---

## ⚙️ Step 1: Run Prometheus in Docker

Create a Prometheus container:

```bash
docker run -d \
  --name prometheus \
  -p 9090:9090 \
  -v /home/ubuntu/prometheus.yml:/etc/prometheus/prometheus.yml \
  -v /home/ubuntu/alert.rules.yml:/etc/prometheus/alert.rules.yml \
  prom/prometheus
```
---

## ⚙️ Step 2: Run Blackbox Exporter

Blackbox Exporter probes endpoints such as HTTP, HTTPS, TCP, etc.

```bash
docker run -d \
  --name blackbox_exporter \
  -p 9115:9115 \
  -v /home/ubuntu/blackbox.yml:/etc/blackbox_exporter/config.yml \
  prom/blackbox-exporter
```

### Example blackbox.yml

```
modules:
  http_2xx:
    prober: http
    timeout: 5s
    http:
      preferred_ip_protocol: "ip4"
```
---

## ⚙️ Step 3: Configure Prometheus Scrape Job

Add the following to your prometheus.yml:

```
global:
  scrape_interval: 15s
  evaluation_interval: 15s

scrape_configs:
  # 1. Prometheus itself
  - job_name: 'prometheus'
    static_configs:
      - targets: ['localhost:9090']
  - job_name: 'app_homepage'
    metrics_path: /probe
    params:
      module: [http_2xx]
    static_configs:
      - targets:
          - http://norflux-web:3005
          - http://event-app:3000
          - http://mongodb:27017
          - http://chat-app:8087
    relabel_configs:
      - source_labels: [__address__]
        target_label: __param_target
      - source_labels: [__param_target]
        target_label: instance
      - target_label: __address__
        replacement: blackbox_exporter:9115
  - job_name: 'blackbox_exporter'  # collect blackbox exporter's operational metrics.
    static_configs:
      - targets: ['blackbox_exporter:9115']
rule_files:
  - "alert.rules.yml"

alerting:
  alertmanagers:
    - static_configs:
        - targets: ['alertmanager:9093']
```
---

## ⚙️ Step 5: Setup Alertmanager

Run Alertmanager in Docker:

```
docker run -d \
  --name alertmanager \
  -p 9093:9093 \
  -v /home/ubuntu/alertmanager.yml:/etc/alertmanager/alertmanager.yml \
  -v /home/ubuntu/telegram.tmpl:/etc/alertmanager/telegram.tmpl \
  prom/alertmanager
```

Example alertmanager.yml

```
global:
  resolve_timeout: 5m

templates:
  - '/etc/alertmanager/telegram.tmpl'
route:
  group_by: ['alertname']
  group_wait: 10s
  group_interval: 10s
  repeat_interval: 60s
  receiver: 'telegram'


receivers:
  - name: 'telegram'
    telegram_configs:
      - bot_token: '8246062569:abcdee'
        chat_id: 6020958547
        message: '{{ template "telegram.norflux.message" . }}'
```

Example alert.rules.yml

```
groups:
- name: app.rules
  rules:
  - alert: WebsiteDown
    expr: probe_success{job="app_homepage", instance="http://norflux-web:3005"} == 0
    for: 30s
    labels:
      severity: critical
    annotations:
      summary: "Norflux app is DOWN 🚨"
      description: "The app at {{ $labels.instance }} is not responding"
  - alert: EventAppDown
    expr: probe_success{job="app_homepage", instance="http://event-app:3000"} == 0
    for: 30s
    labels:
      severity: critical
    annotations:
      summary: "Event app is DOWN 🚨"
      description: "The app at {{ $labels.instance }} is not responding"
  - alert: ChatAppDown
    expr: probe_success{job="app_homepage", instance="http://chat-app:8087"} == 0
    for: 30s
    labels:
      severity: critical
    annotations:
      summary: "Chat app is DOWN 🚨"
      description: "The app at {{ $labels.instance }} is not responding"
  - alert: MongoDBDown
    expr: probe_success{job="app_homepage", instance="http://mongodb:27017"} == 0
    for: 30s
    labels:
      severity: critical
    annotations:
      summary: "MongoDB is DOWN 🚨"
      description: "The app at {{ $labels.instance }} is not responding"
```
---

## ⚙️ Step 6: Telegram Custom Template

Create telegram.tmpl for richer alert messages.

```
{{ define "telegram.norflux.message" }}
{{ range .Alerts }}
Status: {{ .Status | toUpper }}
Alert: {{ .Labels.alertname }}
{{- if .Labels.severity }}
Severity: {{ .Labels.severity | toUpper }}
{{ end }}
{{ if eq .Status "resolved" }}
✅ **App is Up Now!**
📖 The app at `{{ .Labels.instance }}` is now responding normally.
{{ else }}
📝 Summary: {{ .Annotations.summary }}
📖 Description: {{ .Annotations.description }}
{{ end }}
{{ end }}
{{ end }}
```

---

## 🚀 Step 7: Restart All Containers

After updating configuration files, restart containers to apply changes:

```
docker restart prometheus alertmanager blackbox_exporter
```

## Some useful commands 

```
curl -sL "http://localhost:9115/probe?target=http://norflux-web:3005&module=http_2xx" | grep probe_success
```

```
curl -o /dev/null -s -w "%{http_code}\n" http://localhost:8082
```
