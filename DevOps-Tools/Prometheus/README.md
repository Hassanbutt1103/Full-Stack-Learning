# Prometheus – Complete Learning Guide

## 1. Prometheus Kya Hai?

Prometheus aik open-source monitoring aur alerting toolkit hai jo applications, servers, databases aur infrastructure ki performance aur health monitor karne ke liye use hota hai.

Prometheus ka main purpose system se metrics collect karna, unhein store karna aur un metrics ko analyze karna hai.

Example:

Agar aapki application aik VPS par deployed hai, to aap Prometheus ki madad se monitor kar sakte hain:

- Server ki CPU usage kitni hai?
- RAM kitni use ho rahi hai?
- Disk space kitni available hai?
- Application kitni requests receive kar rahi hai?
- API response time kitna hai?
- Kitni requests fail ho rahi hain?
- Database kitne active connections use kar raha hai?
- Kya application down ho gayi hai?

Prometheus in tamam metrics ko collect aur store karta hai.

Official Website: https://prometheus.io/

Documentation: https://prometheus.io/docs/introduction/overview/

---

## 2. Prometheus Kyun Use Karte Hain?

Production applications mein sirf application deploy karna enough nahi hota. Humein continuously monitor karna hota hai ke application properly work kar rahi hai ya nahi.

Prometheus ki madad se:

1. Application performance monitor kar sakte hain.
2. Server resources monitor kar sakte hain.
3. API request metrics collect kar sakte hain.
4. Application errors track kar sakte hain.
5. Database performance monitor kar sakte hain.
6. Custom application metrics create kar sakte hain.
7. Alerts configure kar sakte hain.
8. Historical metrics analyze kar sakte hain.

### Real-World Example

Suppose aapki Node.js API production mein deployed hai.

Normally aapko pata nahi chalega ke:

- CPU 95% tak chali gayi hai.
- RAM almost full hai.
- API response time 5 seconds ho gaya hai.
- Error rate increase ho raha hai.

Prometheus ye metrics collect karega aur alerting system ke through aapko notify bhi kar sakta hai.

---

## 3. Prometheus Architecture

Prometheus multiple components ke combination se work karta hai.

### Main Components

| Component | Description |
|---|---|
| Prometheus Server | Metrics collect aur store karta hai |
| Exporters | External systems ke metrics expose karte hain |
| Client Libraries | Applications mein custom metrics create karti hain |
| PromQL | Metrics query aur analyze karne ki language |
| Alertmanager | Alerts manage aur forward karta hai |
| Grafana | Metrics ko visual dashboards mein show karta hai |
| Pushgateway | Short-lived jobs ke metrics receive karta hai |

### Architecture Flow

```text
        Node.js Application
                 |
                 |
          /metrics endpoint
                 |
                 v
          Prometheus Server
                 |
        +--------+--------+
        |                 |
        v                 v
    Time Series       PromQL Queries
      Database             |
                            v
                         Grafana
                            |
                            v
                       Dashboard


        Node Exporter
              |
              v
       Prometheus Server


        Alert Rules
              |
              v
         Alertmanager
              |
       +------+------+
       |             |
       v             v
     Email         Slack
```

### Prometheus Server

Prometheus server ka main kaam metrics collect karna aur time-series database mein store karna hai.

Ye configured targets ko regularly scrape karta hai.

Example:

```text
http://localhost:3000/metrics
```

Prometheus is endpoint se application ke metrics collect kar sakta hai.

### Exporters

Exporters external systems ke metrics ko Prometheus-compatible format mein expose karte hain.

Examples:

- Node Exporter: Linux server metrics
- PostgreSQL Exporter: PostgreSQL database metrics
- Redis Exporter: Redis metrics
- Blackbox Exporter: HTTP, DNS aur network endpoint monitoring

Official Exporters:
https://prometheus.io/docs/instrumenting/exporters/

---

## 4. Prometheus Kaise Work Karta Hai?

Prometheus pull-based monitoring model use karta hai.

Iska matlab hai ke Prometheus khud monitoring targets se metrics fetch karta hai.

Is process ko scraping kehte hain.

Example:

```text
Prometheus Server
       |
       | Every 15 seconds
       |
       v
http://localhost:3000/metrics
       |
       v
Application Metrics
       |
       v
Time Series Database
```

Agar scrape interval 15 seconds configured hai, to Prometheus har 15 seconds baad target se metrics collect karega.

### Metrics Endpoint

Application apne metrics aik endpoint par expose karti hai:

```text
GET /metrics
```

Example response:

```text
http_requests_total{method="GET",status="200"} 150

http_requests_total{method="POST",status="201"} 50

app_active_connections 10

process_cpu_seconds_total 25.5
```

Prometheus isi data ko scrape karke store karta hai.

---

## 5. Time Series Database Kya Hai?

Prometheus apne metrics ko Time Series Database (TSDB) mein store karta hai.

Time series ka matlab hai kisi metric ki value ko time ke sath record karna.

Example:

```text
CPU Usage

10:00 AM -> 20%
10:01 AM -> 35%
10:02 AM -> 45%
10:03 AM -> 80%
10:04 AM -> 95%
```

Prometheus har metric ke sath timestamp aur labels store karta hai.

Example:

```text
http_requests_total{
    method="GET",
    status="200",
    service="api"
} 150
```

Is metric mein:

- Metric name: `http_requests_total`
- method: `GET`
- status: `200`
- service: `api`
- Value: `150`

Labels metrics ko filter aur group karne mein help karte hain.

---

## 6. Prometheus Installation

Prometheus Linux, Docker aur Kubernetes environments mein install kiya ja sakta hai.

### Docker Installation

Docker ke through Prometheus run karna convenient hai.

```bash
docker run -d \
  --name prometheus \
  -p 9090:9090 \
  prom/prometheus
```

Browser mein open karein:

```text
http://localhost:9090
```

Prometheus UI available ho jayega.

Official Docker Image:

https://hub.docker.com/r/prom/prometheus

### Docker Compose Installation

Project structure:

```text
monitoring/
│
├── docker-compose.yml
│
└── prometheus/
    └── prometheus.yml
```

`docker-compose.yml`:

```yaml
services:

  prometheus:
    image: prom/prometheus
    container_name: prometheus

    ports:
      - "9090:9090"

    volumes:
      - ./prometheus/prometheus.yml:/etc/prometheus/prometheus.yml
      - prometheus_data:/prometheus

    command:
      - "--config.file=/etc/prometheus/prometheus.yml"
      - "--storage.tsdb.path=/prometheus"

    restart: unless-stopped

volumes:
  prometheus_data:
```

Run:

```bash
docker compose up -d
```

Check:

```bash
docker ps
```

Stop:

```bash
docker compose down
```

---

## 7. Prometheus Configuration

Prometheus ki main configuration file `prometheus.yml` hoti hai.

Is file mein define hota hai:

- Metrics kitni der baad collect karne hain?
- Konsi applications monitor karni hain?
- Konsay exporters monitor karne hain?
- Konsi alert rules load karni hain?

Example:

```yaml
global:
  scrape_interval: 15s
  evaluation_interval: 15s

scrape_configs:

  - job_name: "prometheus"

    static_configs:
      - targets:
          - "localhost:9090"

  - job_name: "node-app"

    static_configs:
      - targets:
          - "host.docker.internal:3000"
```

### Configuration Explanation

`global`:

Global configuration define karta hai.

`scrape_interval`:

Metrics collect karne ka interval define karta hai.

`evaluation_interval`:

Prometheus alerting aur recording rules kitni der baad evaluate karega.

`job_name`:

Monitoring job ka naam define karta hai.

`targets`:

Un servers ya applications ke addresses jinse metrics collect karne hain.

Note: Docker Linux environment mein `host.docker.internal` automatically available na ho to host-gateway configuration ya shared Docker network use karein.

---

## 8. Prometheus Metrics Types

Prometheus mein commonly four metric types use hoti hain.

### 1. Counter

Counter aik aisa metric hai jiski value continuously increase hoti hai.

Ye normally reset hone tak decrease nahi hota.

Examples:

- Total HTTP requests
- Total successful payments
- Total failed requests
- Total database queries

Example:

```text
http_requests_total 1500
```

Application mein har request par counter increment ho sakta hai.

```javascript
httpRequests.inc();
```

### 2. Gauge

Gauge aik aisa metric hai jiski value increase bhi ho sakti hai aur decrease bhi.

Examples:

- Current CPU usage
- Current RAM usage
- Active users
- Active database connections
- Queue size

Example:

```text
active_users 25
```

Code:

```javascript
activeUsers.set(25);
```

### 3. Histogram

Histogram observations ko configurable buckets mein organize karta hai.

Ye response time aur request duration measure karne ke liye useful hai.

Example:

```text
http_request_duration_seconds_bucket{
  le="0.1"
} 50
```

Iska use latency distribution analyze karne ke liye hota hai.

### 4. Summary

Summary observations ka count, sum aur configured quantiles expose kar sakta hai.

Example:

```text
http_request_duration_seconds_count 100

http_request_duration_seconds_sum 25.5
```

Summary aur Histogram dono latency monitoring ke liye useful hain, lekin inki aggregation capabilities different hoti hain.

---

## 9. PromQL Kya Hai?

PromQL ka full form Prometheus Query Language hai.

Ye Prometheus ki query language hai jo metrics retrieve, filter, calculate aur analyze karne ke liye use hoti hai.

Official Documentation:

https://prometheus.io/docs/prometheus/latest/querying/basics/

### Basic Query

```promql
http_requests_total
```

Ye tamam available `http_requests_total` time series return karega.

### Filter by Label

```promql
http_requests_total{method="GET"}
```

Sirf GET requests show hongi.

### Multiple Conditions

```promql
http_requests_total{
  method="GET",
  status="200"
}
```

Sirf successful GET requests return hongi.

### Not Equal

```promql
http_requests_total{
  status!="200"
}
```

Status 200 ke ilawa requests show hongi.

### Regular Expression

```promql
http_requests_total{
  status=~"5.."
}
```

HTTP 5xx status codes filter karega.

### Rate Function

```promql
rate(http_requests_total[5m])
```

Last 5 minutes ke andar per-second average increase calculate karega.

Ye request rate monitoring ke liye useful hai.

### Sum Function

```promql
sum(http_requests_total)
```

Tamam matching time series ka total return karega.

### Average

```promql
avg(cpu_usage)
```

CPU usage ka average calculate karega.

### Maximum

```promql
max(memory_usage)
```

Maximum memory usage return karega.

### Group By

```promql
sum by (status) (
  http_requests_total
)
```

HTTP status ke according requests group karega.

### Error Rate

```promql
sum(rate(http_requests_total{status=~"5.."}[5m]))
/
sum(rate(http_requests_total[5m]))
```

Ye 5xx error requests ka ratio calculate karega.

---

## 10. Node.js Application Ko Prometheus Se Connect Karna

Node.js application mein Prometheus metrics collect karne ke liye `prom-client` library use kar sakte hain.

Installation:

```bash
npm install prom-client
```

### Express Example

`server.js`:

```javascript
const express = require("express");
const client = require("prom-client");

const app = express();

const register = new client.Registry();

client.collectDefaultMetrics({
  register,
});
```

Default metrics process aur runtime information provide karti hain.

### Custom Counter

```javascript
const httpRequests = new client.Counter({
  name: "http_requests_total",
  help: "Total HTTP requests",
  labelNames: ["method", "status"],
});

register.registerMetric(httpRequests);
```

### Custom Gauge

```javascript
const activeUsers = new client.Gauge({
  name: "active_users",
  help: "Currently active users",
});

register.registerMetric(activeUsers);
```

### Custom Histogram

```javascript
const requestDuration = new client.Histogram({
  name: "http_request_duration_seconds",
  help: "HTTP request duration",
  buckets: [0.1, 0.3, 0.5, 1, 2, 5],
});

register.registerMetric(requestDuration);
```

### Middleware

```javascript
app.use((req, res, next) => {
  const end = requestDuration.startTimer();

  res.on("finish", () => {
    httpRequests.inc({
      method: req.method,
      status: String(res.statusCode),
    });

    end();
  });

  next();
});
```

### Metrics Endpoint

```javascript
app.get("/metrics", async (req, res) => {
  res.set("Content-Type", register.contentType);

  res.end(await register.metrics());
});
```

### Normal API Route

```javascript
app.get("/", (req, res) => {
  res.json({
    message: "Application is running",
  });
});
```

### Start Server

```javascript
app.listen(3000, () => {
  console.log("Server running on port 3000");
});
```

Ab browser mein open karein:

```text
http://localhost:3000/metrics
```

Aapko application ke metrics show honge.

**Important:** Real production application mein `/metrics` endpoint ko public internet se protect karein. Is endpoint ko private monitoring network, firewall ya authentication ke through accessible rakhein.

---

## 11. Prometheus Exporters

Exporters external systems ka data Prometheus-compatible metrics format mein expose karte hain.

### Node Exporter

Node Exporter Linux server ke system-level metrics collect karta hai.

Ye monitor karta hai:

- CPU usage
- Memory usage
- Disk usage
- Disk I/O
- Network traffic
- System load

Official Documentation:

https://prometheus.io/docs/guides/node-exporter/

Docker example:

```bash
docker run -d \
  --name node-exporter \
  -p 9100:9100 \
  prom/node-exporter
```

Metrics endpoint:

```text
http://localhost:9100/metrics
```

Prometheus configuration:

```yaml
scrape_configs:

  - job_name: "node-exporter"

    static_configs:
      - targets:
          - "node-exporter:9100"
```

### PostgreSQL Exporter

PostgreSQL database monitor karne ke liye PostgreSQL Exporter use hota hai.

Ye database-related metrics provide karta hai:

- Database connections
- Transactions
- Database size
- Locks
- Query statistics
- Replication information

Official Repository:

https://github.com/prometheus-community/postgres_exporter

### Redis Exporter

Redis performance monitor karne ke liye Redis Exporter use hota hai.

Metrics:

- Connected clients
- Memory usage
- Total commands
- Cache hits
- Cache misses
- Keyspace information

Official Repository:

https://github.com/oliver006/redis_exporter

### Blackbox Exporter

Blackbox Exporter external services ki availability check karta hai.

Examples:

- Website HTTP status
- API availability
- DNS resolution
- TCP connectivity
- SSL certificate monitoring

Official Repository:

https://github.com/prometheus/blackbox_exporter

---

## 12. Grafana Integration

Prometheus metrics collect aur store karta hai, jabke Grafana un metrics ko dashboards aur graphs ki form mein visualize karta hai.

Grafana ki madad se aap:

- CPU usage graphs
- Memory usage dashboards
- API request charts
- Error rate graphs
- Database monitoring dashboards
- Server health dashboards

create kar sakte hain.

Official Website:

https://grafana.com/

### Grafana Docker Installation

```bash
docker run -d \
  --name grafana \
  -p 3001:3000 \
  grafana/grafana
```

Browser:

```text
http://localhost:3001
```

Default credentials aam tor par:

```text
Username: admin
Password: admin
```

First login par password change karna hota hai.

### Prometheus Data Source Add Karna

1. Grafana open karein.
2. Connections section mein jayein.
3. Data Sources open karein.
4. Add data source select karein.
5. Prometheus select karein.
6. Prometheus URL configure karein.

Docker Compose shared network mein URL:

```text
http://prometheus:9090
```

Agar Grafana aur Prometheus alag containers mein hain to unhein same Docker network par hona chahiye.

Ab Grafana Prometheus se metrics read kar sakta hai.

### Dashboard Example

CPU Usage:

```promql
100 - (
  avg by (instance) (
    rate(node_cpu_seconds_total{mode="idle"}[5m])
  ) * 100
)
```

Memory Usage Percentage:

```promql
(
  1 -
  node_memory_MemAvailable_bytes
  /
  node_memory_MemTotal_bytes
) * 100
```

Disk Usage Percentage:

```promql
(
  1 -
  node_filesystem_avail_bytes{
    mountpoint="/",
    fstype!=""
  }
  /
  node_filesystem_size_bytes{
    mountpoint="/",
    fstype!=""
  }
) * 100
```

---

## 13. Alertmanager

Alertmanager Prometheus ke alert notifications ko manage karta hai.

Agar application ya server mein koi problem detect hoti hai to Prometheus alert generate karta hai aur Alertmanager ko send karta hai.

Alertmanager notification routing, grouping, silencing aur inhibition handle karta hai.

Notifications different channels par bheji ja sakti hain:

- Email
- Slack
- Webhook
- PagerDuty
- Other supported integrations

Official Documentation:

https://prometheus.io/docs/alerting/latest/alertmanager/

### Alert Rules

Example: Agar CPU usage 80% se zyada ho jaye to alert generate karein.

`alerts.yml`:

```yaml
groups:

  - name: server-alerts

    rules:

      - alert: HighCPUUsage

        expr: |
          100 - (
            avg by (instance) (
              rate(node_cpu_seconds_total{mode="idle"}[5m])
            ) * 100
          ) > 80

        for: 5m

        labels:
          severity: warning

        annotations:
          summary: "High CPU Usage"
          description: "CPU usage is above 80%."
```

### Alert Rule Explanation

`alert`:

Alert ka naam.

`expr`:

PromQL condition.

`for`:

Condition kitni der continuously true rehni chahiye.

`labels`:

Alert ki severity aur additional labels.

`annotations`:

Alert ki description aur summary.

### Prometheus Configuration Mein Alert Rules Add Karna

```yaml
rule_files:
  - "alerts.yml"
```

Alertmanager ko configure karne ke liye:

```yaml
alerting:
  alertmanagers:
    - static_configs:
        - targets:
            - "alertmanager:9093"
```

---

## 14. Recording Rules

Recording Rules frequently used PromQL queries ko precompute karke naye time series ke naam se store karti hain.

Agar aapki dashboard mein aik complex query repeatedly run hoti hai, to recording rule performance improve kar sakti hai.

Example:

```yaml
groups:

  - name: api-performance

    rules:

      - record: api:http_requests:rate5m

        expr: |
          sum by (job) (
            rate(http_requests_total[5m])
          )
```

Ab aap simple query use kar sakte hain:

```promql
api:http_requests:rate5m
```

Official Documentation:

https://prometheus.io/docs/prometheus/latest/configuration/recording_rules/

---

## 15. Pushgateway

Prometheus normally pull-based monitoring use karta hai.

Lekin kuch short-lived jobs aisi hoti hain jo Prometheus ke next scrape se pehle complete ho jati hain.

Example:

- Cron jobs
- Backup scripts
- Scheduled reports
- Batch processing

Aise cases mein Pushgateway use kiya ja sakta hai.

Pushgateway temporary jobs ke metrics receive karta hai aur Prometheus unhein scrape karta hai.

Official Documentation:

https://prometheus.io/docs/practices/pushing/

Note: Pushgateway ko har application ke liye use nahi karna chahiye. Long-running services ke liye normal pull-based scraping preferred hai.

---

## 16. Prometheus With Kubernetes

Prometheus Kubernetes environments mein applications aur infrastructure monitor karne ke liye commonly use hota hai.

Ye monitor kar sakta hai:

- Kubernetes Nodes
- Pods
- Containers
- Deployments
- CPU usage
- Memory usage
- Application metrics
- Cluster health

Kubernetes mein Prometheus deployment ke liye Prometheus Operator aur kube-prometheus-stack popular options hain.

### Helm Installation

```bash
helm repo add prometheus-community \
  https://prometheus-community.github.io/helm-charts

helm repo update
```

Install:

```bash
helm install monitoring \
  prometheus-community/kube-prometheus-stack
```

Is stack mein Prometheus, Grafana, Alertmanager aur related monitoring components include hote hain.

Official Helm Chart:

https://github.com/prometheus-community/helm-charts

---

## 17. Prometheus With Hono.js

Agar aap Hono.js se backend API build kar rahe hain to `prom-client` ki madad se metrics expose kar sakte hain.

Installation:

```bash
npm install prom-client
```

Example:

```typescript
import { Hono } from "hono";
import client from "prom-client";

const app = new Hono();

const register = new client.Registry();

client.collectDefaultMetrics({
  register,
});

const requestCounter = new client.Counter({
  name: "http_requests_total",
  help: "Total HTTP requests",
  labelNames: ["method", "status"],
});

register.registerMetric(requestCounter);

app.use("*", async (c, next) => {
  await next();

  requestCounter.inc({
    method: c.req.method,
    status: String(c.res.status),
  });
});

app.get("/metrics", async (c) => {
  return c.text(await register.metrics(), 200, {
    "Content-Type": register.contentType,
  });
});

app.get("/", (c) => {
  return c.json({
    message: "Hono API is running",
  });
});

export default app;
```

Ye example Node.js-compatible Hono runtime ke liye hai. Cloudflare Workers jaise environments mein runtime compatibility aur metrics exposure ka approach different ho sakta hai.

---

## 18. Prometheus vs Grafana

Dono tools monitoring ecosystem mein important hain lekin inka purpose different hai.

| Feature | Prometheus | Grafana |
|---|---|---|
| Main Purpose | Metrics collection | Data visualization |
| Data Storage | Built-in TSDB | External data sources |
| Query Language | PromQL | Data-source-specific queries |
| Metrics Scraping | Yes | No |
| Alerting | Yes | Yes |
| Dashboards | Basic UI | Advanced dashboards |
| Exporters | Supported | Not its main role |

Simple Example:

- Prometheus metrics collect aur store karega.
- Grafana un metrics ko charts aur dashboards mein show karega.
- Alertmanager notifications manage karega.

---

## 19. Prometheus vs Other Monitoring Tools

| Tool | Main Purpose |
|---|---|
| Prometheus | Metrics monitoring and alerting |
| Grafana | Dashboards and visualization |
| Zabbix | Infrastructure monitoring |
| Datadog | Cloud monitoring and observability |
| Nagios | Infrastructure and service monitoring |
| OpenTelemetry | Telemetry instrumentation and collection |
| ELK Stack | Logs collection and analysis |

Prometheus metrics monitoring ke liye popular choice hai, jabke complete observability ke liye logs, traces aur metrics ko combine karna useful hota hai.

---

## 20. Prometheus Storage and Retention

Prometheus collected metrics ko local time-series database mein store karta hai.

Storage configuration:

```bash
--storage.tsdb.path=/prometheus
```

Retention example:

```bash
--storage.tsdb.retention.time=15d
```

Iska matlab hai ke metrics approximately 15 days tak retain hongi.

Docker Compose mein:

```yaml
command:
  - "--config.file=/etc/prometheus/prometheus.yml"
  - "--storage.tsdb.path=/prometheus"
  - "--storage.tsdb.retention.time=15d"
```

Production mein persistent storage volume aur backup strategy configure karna zaroori hai.

Prometheus ko long-term storage ke liye remote-write compatible systems ke sath integrate bhi kiya ja sakta hai.

---

## 21. Prometheus Security

Production environment mein Prometheus ko secure rakhna important hai.

Important practices:

1. Prometheus UI ko public internet par expose na karein.
2. Monitoring endpoints ko private network tak restrict karein.
3. Firewall rules configure karein.
4. Sensitive information metrics labels mein store na karein.
5. High-cardinality labels avoid karein.
6. Authentication aur reverse proxy security configure karein.
7. Alertmanager webhooks secure rakhein.
8. Persistent data ka backup maintain karein.
9. Prometheus configuration regularly update karein.
10. Metrics endpoints par sensitive application information expose na karein.

### High Cardinality Kya Hai?

Agar metric ke labels mein continuously unique values add hoti rahein to time-series count bohat zyada increase ho sakta hai.

Bad Example:

```text
http_requests_total{
  user_id="123456"
}
```

Har user ke liye new time series create ho sakti hai.

Better Example:

```text
http_requests_total{
  method="GET",
  status="200"
}
```

User IDs, email addresses, request IDs aur unique URLs ko labels mein rakhne se avoid karein.

---

## 22. Production Monitoring Architecture

Aik typical production architecture kuch is tarah ho sakti hai:

```text
                  Internet
                     |
                     v
                  Nginx
                     |
                     v
               Node.js / Hono
                     |
            +--------+--------+
            |                 |
            v                 v
        PostgreSQL          Redis
            |                 |
            +--------+--------+
                     |
                     v
              Exporters / Metrics
                     |
                     v
                Prometheus
                     |
             +-------+-------+
             |               |
             v               v
           Grafana       Alertmanager
             |               |
             v               v
         Dashboards     Email / Slack
```

Is architecture mein:

- Nginx incoming traffic handle karega.
- Node.js/Hono API application logic execute karegi.
- PostgreSQL data store karega.
- Redis caching handle karega.
- Exporters infrastructure aur database metrics expose karenge.
- Prometheus metrics collect karega.
- Grafana dashboards show karega.
- Alertmanager alerts forward karega.

---

## 23. Useful PromQL Queries

### Total HTTP Requests

```promql
sum(http_requests_total)
```

### Requests Per Second

```promql
sum(rate(http_requests_total[5m]))
```

### Successful Requests

```promql
sum(http_requests_total{status=~"2.."})
```

### Failed Requests

```promql
sum(http_requests_total{status=~"5.."})
```

### 5xx Error Rate

```promql
sum(rate(http_requests_total{status=~"5.."}[5m]))
```

### Average Request Duration

```promql
rate(http_request_duration_seconds_sum[5m])
/
rate(http_request_duration_seconds_count[5m])
```

### 95th Percentile Latency

```promql
histogram_quantile(
  0.95,
  sum by (le) (
    rate(http_request_duration_seconds_bucket[5m])
  )
)
```

### Target Availability

```promql
up
```

### Down Targets

```promql
up == 0
```

---

## 24. Common Prometheus Commands

Check Docker container:

```bash
docker ps
```

View Prometheus logs:

```bash
docker logs prometheus
```

Restart Prometheus:

```bash
docker restart prometheus
```

Check configuration:

```bash
promtool check config prometheus.yml
```

Check alert rules:

```bash
promtool check rules alerts.yml
```

Reload configuration (agar lifecycle reload enable kiya gaya ho):

```bash
curl -X POST http://localhost:9090/-/reload
```

Note: Reload endpoint default configuration mein necessarily enabled nahi hota. Iske liye `--web.enable-lifecycle` flag configure karna hota hai.

---

## 25. Common Prometheus Problems

### Problem 1: Target Down

Possible reasons:

- Application running nahi hai.
- Wrong target address.
- Port blocked hai.
- Docker network issue.
- Metrics endpoint available nahi.

Check:

```text
http://localhost:9090/targets
```

### Problem 2: No Data Found

Possible reasons:

- Metric name incorrect hai.
- Application metrics expose nahi kar rahi.
- Prometheus scraping fail ho rahi hai.
- Query labels match nahi kar rahe.

### Problem 3: High Storage Usage

Possible reasons:

- Retention period bohat long hai.
- High-cardinality labels.
- Bohat zyada metrics collect ho rahi hain.

### Problem 4: Grafana Data Not Showing

Check:

- Prometheus datasource URL.
- Docker network.
- Prometheus target health.
- PromQL query.
- Time range selection.

---

## 26. Recommended Project Structure

Agar aap apni application ke sath Prometheus integrate karna chahte hain to monitoring folder kuch is tarah organize kar sakte hain:

```text
project/
│
├── src/
│   ├── routes/
│   ├── services/
│   ├── middleware/
│   └── metrics/
│       └── prometheus.ts
│
├── monitoring/
│   ├── prometheus/
│   │   ├── prometheus.yml
│   │   └── alerts.yml
│   │
│   ├── grafana/
│   │   └── dashboards/
│   │
│   └── docker-compose.yml
│
├── Dockerfile
├── package.json
└── README.md
```

Is structure mein application code aur monitoring configuration separate rehti hai.

---

## 27. Learning Roadmap

Prometheus ko properly learn karne ke liye ye sequence follow karein:

### Beginner

- Monitoring fundamentals
- Metrics kya hoti hain?
- Prometheus architecture
- Prometheus installation
- Configuration file
- Scraping mechanism
- Metrics endpoint

### Intermediate

- Counter
- Gauge
- Histogram
- Summary
- PromQL
- Node Exporter
- PostgreSQL Exporter
- Redis Exporter
- Grafana dashboards

### Advanced

- Alertmanager
- Recording Rules
- Alert Rules
- Docker monitoring
- Kubernetes monitoring
- Prometheus Operator
- Service Discovery
- Remote Write
- High Availability
- Storage Optimization
- Production Monitoring

---

## 28. Practical Projects

### Project 1: Linux Server Monitoring

Ubuntu VPS par Prometheus aur Node Exporter install karein.

Monitor:

- CPU
- RAM
- Disk
- Network
- System load

### Project 2: Node.js API Monitoring

Node.js API mein `prom-client` integrate karein.

Track:

- Total requests
- Failed requests
- Response time
- Active connections

### Project 3: PostgreSQL Monitoring

PostgreSQL Exporter configure karein.

Monitor:

- Active connections
- Database size
- Transactions
- Locks

### Project 4: Redis Monitoring

Redis Exporter configure karein.

Monitor:

- Memory
- Connected clients
- Cache hits
- Cache misses

### Project 5: Complete Monitoring Stack

Docker Compose ke through ye services run karein:

```text
Prometheus
Grafana
Node Exporter
PostgreSQL Exporter
Redis Exporter
Alertmanager
```

Grafana mein complete monitoring dashboard create karein.

---

## 29. Official Documentation and Resources

| Resource | Link |
|---|---|
| Prometheus Website | https://prometheus.io/ |
| Getting Started | https://prometheus.io/docs/prometheus/latest/getting_started/ |
| Prometheus Architecture | https://prometheus.io/docs/introduction/overview/ |
| PromQL Basics | https://prometheus.io/docs/prometheus/latest/querying/basics/ |
| PromQL Functions | https://prometheus.io/docs/prometheus/latest/querying/functions/ |
| Exporters | https://prometheus.io/docs/instrumenting/exporters/ |
| Node Exporter | https://prometheus.io/docs/guides/node-exporter/ |
| Alertmanager | https://prometheus.io/docs/alerting/latest/alertmanager/ |
| Grafana | https://grafana.com/docs/ |
| Prometheus GitHub | https://github.com/prometheus/prometheus |
| prom-client | https://github.com/siimon/prom-client |

---

## 30. Final Summary

Prometheus aik powerful open-source monitoring aur alerting system hai jo applications, servers, databases aur infrastructure ki performance monitor karne ke liye use hota hai.

Iske important components:

- Prometheus: Metrics collect aur store karta hai.
- PromQL: Metrics query aur analyze karta hai.
- Exporters: External systems ke metrics expose karte hain.
- Grafana: Metrics ko dashboards mein visualize karta hai.
- Alertmanager: Notifications aur alerts manage karta hai.

**Recommended Learning Practice:**

Sab se pehle Ubuntu VPS par Node Exporter aur Prometheus install karein. Phir apni Node.js ya Hono API mein `prom-client` integrate karein aur Grafana ke through CPU, RAM, API requests aur response time ka dashboard banayein.