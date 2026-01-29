# Grafana & Prometheus Server Monitoring Setup

## 📌 Overview
This project demonstrates a **basic server monitoring setup** using **Prometheus** and **Grafana**.  
Node Exporter collects system metrics from Linux servers, which Prometheus scrapes and Grafana visualizes in dashboards.  

This is a hands-on practice for **SysAdmin / DevOps skills**.

---

## 🖥️ Environment

| Component           | Details                       |
|--------------------|-------------------------------|
| Monitoring Server   | AlmaLinux 9                   |
| Target Server       | Ubuntu 24.01                  |
| Prometheus          | Standalone binary             |
| Node Exporter       | Standalone binary             |
| Grafana             | Official package              |
| Dashboard           | Grafana.com ID: **14513**     |

---

## 🧱 Architecture

[ Linux Servers ]
| (Node Exporter :9100)
v
[ Prometheus :9090 ]
|
v
[ Grafana :3000 ]


---

## ⚙️ Installation Steps

### 1. Node Exporter (on all servers)
1. Download latest Node Exporter:
```bash
wget https://github.com/prometheus/node_exporter/releases/latest/download/node_exporter-1.10.2.linux-amd64.tar.gz

2. Extract:

tar xvfz node_exporter-1.10.2.linux-amd64.tar.gz

Move binary:

sudo mv node_exporter-1.10.2.linux-amd64/node_exporter /usr/local/bin/
sudo chown root:root /usr/local/bin/node_exporter
sudo chmod +x /usr/local/bin/node_exporter


Create systemd service:

# /etc/systemd/system/node_exporter.service
[Unit]
Description=Node Exporter
After=network.target

[Service]
User=root
ExecStart=/usr/local/bin/node_exporter
Restart=always

[Install]
WantedBy=multi-user.target


Enable and start service:

sudo systemctl daemon-reload
sudo systemctl enable --now node_exporter
sudo systemctl status node_exporter


Verify metrics:

curl http://localhost:9100/metrics

2. Prometheus (on AlmaLinux monitoring server)

Download Prometheus:

wget https://github.com/prometheus/prometheus/releases/latest/download/prometheus-2.53.0.linux-amd64.tar.gz
tar xvf prometheus-2.53.0.linux-amd64.tar.gz
sudo mv prometheus-2.53.0.linux-amd64/prometheus /usr/local/bin/
sudo mv prometheus-2.53.0.linux-amd64/promtool /usr/local/bin/


Prometheus configuration:

# /etc/prometheus/prometheus.yml
global:
  scrape_interval: 15s

scrape_configs:
  - job_name: 'linux_servers'
    static_configs:
      - targets:
        - 172.20.0.199:9100
        - 172.20.0.222:9100


Create systemd service:

# /etc/systemd/system/prometheus.service
[Unit]
Description=Prometheus
After=network.target

[Service]
User=root
ExecStart=/usr/local/bin/prometheus \
  --config.file=/etc/prometheus/prometheus.yml \
  --web.listen-address=:9090
Restart=always

[Install]
WantedBy=multi-user.target


Enable and start service:

sudo systemctl daemon-reload
sudo systemctl enable --now prometheus
sudo systemctl status prometheus


Verify Prometheus is running:

curl http://localhost:9090/api/v1/query?query=up

3. Grafana (on AlmaLinux)

Install Grafana (official repo or package)

Access UI: http://172.20.0.199:3000

Add Prometheus as data source:

URL: http://172.20.0.199:9090

Import dashboard:

Dashboard ID: 14513

Verify:

CPU, memory, network metrics visible

Node Exporter targets UP in Prometheus

⚠️ Issues Faced & Fixes

Prometheus/Node Exporter not starting after reboot

Cause: permissions & SELinux blocking execution

Fix: chmod +x /usr/local/bin/prometheus & SELinux set to permissive or policy adjusted

Grafana unable to query Prometheus

Cause: SELinux blocked Grafana → Prometheus API

Fix: Allow httpd or Grafana access to network via SELinux

✅ Verification

Prometheus targets page shows all servers UP

curl http://localhost:9100/metrics returns metrics

Grafana dashboards display live data
## 📊 Grafana Dashboard

Below is a sample view of the monitoring dashboard:

![Grafana Dashboard](screenshots/graphana.png)

![Grafana Dashboard - Detailed](screenshots/graphana2.png)
