# Linux Server Monitoring Using Prometheus and Grafana

A lightweight server monitoring setup on an **AWS EC2 (Ubuntu 22.04)** instance using **Node Exporter**, **Prometheus**, and **Grafana** to collect, store, and visualize real-time Linux system metrics.

---

## Tech Stack

| Component | Purpose | Port |
| --- | --- | --- |
| **AWS EC2 (Ubuntu 22.04)** | Cloud host running the monitoring stack | `22` (SSH) |
| **Node Exporter** | Collects OS and hardware metrics (`/metrics`) | `9100` |
| **Prometheus** | Scrapes and stores time-series metrics | `9090` |
| **Grafana** | Visualizes metrics through interactive dashboards | `3000` |

---

## Architecture

![Linux Server Monitoring Architecture](screenshot/architecture-diagram.png)

1. **Node Exporter** collects Linux server metrics and exposes them at `http://localhost:9100/metrics`.
2. **Prometheus** periodically scrapes metrics from Node Exporter and itself based on `prometheus.yml`.
3. **Grafana** connects to Prometheus as a data source.
4. **Grafana Dashboards** visualize real-time server health and resource usage.

---

## Monitored Metrics

- **CPU Usage** (system, user, idle, cores)
- **Memory Usage** (total RAM, used, cache/buffer, free, swap)
- **Disk Usage** (root filesystem capacity and I/O)
- **Network Traffic** (inbound and outbound throughput)
- **Server Uptime** (total uptime and system load)

---

## Setup & Verification

### 1. Launch AWS EC2 Instance
- Provision an **Ubuntu Linux 22.04** EC2 instance.
- Allow inbound traffic on ports `3000` (Grafana) and `9090` (Prometheus) in the EC2 Security Group for browser access.

### 2. Configure Prometheus & Node Exporter
Install **Prometheus** and **Node Exporter**, then configure scrape targets in `prometheus.yml`:

```yaml
global:
  scrape_interval: 15s
  evaluation_interval: 15s

scrape_configs:
  - job_name: 'prometheus'
    scrape_interval: 5s
    scrape_timeout: 5s
    static_configs:
      - targets: ['localhost:9090']

  - job_name: node
    static_configs:
      - targets: ['localhost:9100']
```

![Prometheus Configuration File](screenshot/prometheus-config.png)

### 3. Verify Prometheus Web UI & Targets
Open `http://<EC2-PUBLIC-IP>:9090/targets` in your browser. When using the Debian/Ubuntu Prometheus package, select **Use classic web UI** to access the target status view:

![Prometheus Web UI Landing Page](screenshot/prometheus-web-ui.png)

Confirm that both `node` (`localhost:9100/metrics`) and `prometheus` (`localhost:9090/metrics`) targets report a **`UP`** state:

![Prometheus Targets Up Status](screenshot/prometheus-targets.png)

### 4. Configure Grafana Dashboard
1. Install and start **Grafana**, then open `http://<EC2-PUBLIC-IP>:3000`.
2. Add **Prometheus** (`http://localhost:9090`) as a data source.
3. Import the **Node Exporter Full** dashboard and select your `prometheus` data source.

![Grafana Node Exporter Full Dashboard](screenshot/grafana-dashboard.png)

---

## Project Structure

```text
.
├── README.md
└── screenshot/
    ├── architecture-diagram.png
    ├── prometheus-config.png
    ├── prometheus-web-ui.png
    ├── prometheus-targets.png
    └── grafana-dashboard.png
```

---

## Project Status

Monitoring setup completed and Grafana **Node Exporter Full** dashboard verified.

## Author

DevOps Learning Project
# linux-server-monitoring-prometheus-grafana
