# Grafana – Complete Learning Guide

## 1. Grafana Kya Hai?

Grafana aik open-source observability aur data visualization platform hai jo different data sources se information collect karke usay interactive dashboards aur graphs ki form mein display karta hai.

Grafana khud normally metrics collect ya store nahi karta. Ye external data sources se data read karta hai aur usay visualize karta hai.

Example:

Agar aapki application Ubuntu VPS par deployed hai, to Grafana ki madad se aap aik dashboard bana sakte hain jahan:

- CPU usage show ho.
- RAM usage show ho.
- Disk space monitor ho.
- API requests track hon.
- API response time show ho.
- Database connections monitor hon.
- Redis memory usage show ho.
- Application errors track hon.
- Server uptime monitor ho.

Grafana ka main purpose complex technical data ko easy-to-understand visual dashboards mein convert karna hai.

**Official Website:** https://grafana.com/

**Documentation:** https://grafana.com/docs/grafana/latest/

---

## 2. Grafana Kyun Use Karte Hain?

Production application mein sirf backend aur database deploy karna enough nahi hota.

Humein continuously check karna hota hai ke application aur infrastructure properly work kar rahe hain ya nahi.

Grafana ki madad se:

1. Server performance monitor kar sakte hain.
2. CPU aur RAM usage visualize kar sakte hain.
3. API response time track kar sakte hain.
4. Database performance analyze kar sakte hain.
5. Application errors monitor kar sakte hain.
6. Real-time dashboards create kar sakte hain.
7. Alerts configure kar sakte hain.
8. Multiple servers ko aik dashboard par monitor kar sakte hain.
9. Historical data analyze kar sakte hain.
10. Different data sources ko aik platform par visualize kar sakte hain.

### Real-World Example

Suppose aapki Node.js API production mein deployed hai.

Aapko pata karna hai:

- Kitni requests per second receive ho rahi hain?
- API ka average response time kya hai?
- CPU usage kitni hai?
- RAM kitni consume ho rahi hai?
- PostgreSQL mein kitne active connections hain?
- Redis ka cache hit ratio kya hai?

Grafana mein dashboard create karke ye tamam information aik jagah dekh sakte hain.

---

## 3. Grafana Architecture

Grafana multiple components aur data sources ke combination se work karta hai.

### Main Components

| Component | Description |
|---|---|
| Grafana Server | Main application jo dashboards aur queries manage karti hai |
| Data Sources | External systems jahan se data read hota hai |
| Dashboards | Multiple visual panels ka collection |
| Panels | Graphs, tables, gauges aur statistics |
| Queries | Data sources se information retrieve karne ke instructions |
| Variables | Dynamic dashboard filtering |
| Alerting | Conditions ke basis par notifications |
| Plugins | Additional data sources aur visualizations |
| Users and Teams | Access aur permissions management |

### Architecture Flow

```text
       Node.js Application
                |
                v
            Prometheus
                |
                |
                v
             Grafana
                |
       +--------+--------+
       |        |        |
       v        v        v
     Graph    Tables   Gauges
       |        |        |
       +--------+--------+
                |
                v
            Dashboard
```

Multiple data sources ke sath:

```text
          Applications
                |
       +--------+--------+
       |        |        |
       v        v        v
  Prometheus  PostgreSQL  Loki
       |        |        |
       +--------+--------+
                |
                v
             Grafana
                |
       +--------+--------+
       |        |        |
       v        v        v
    Metrics    Logs    Database
       |        |        |
       +--------+--------+
                |
                v
          Grafana Dashboard
```

---

## 4. Grafana vs Prometheus

Grafana aur Prometheus aksar aik sath use hote hain, lekin dono ka purpose different hai.

| Feature | Grafana | Prometheus |
|---|---|---|
| Main Purpose | Data visualization | Metrics collection |
| Metrics Collection | Normally nahi | Yes |
| Data Storage | External data sources par depend karta hai | Built-in TSDB |
| Query Language | Data source specific | PromQL |
| Dashboards | Advanced | Basic UI |
| Alerting | Yes | Yes, Alertmanager ke sath |
| Data Sources | Multiple | Primarily metrics scraping |
| Logs Visualization | Loki waghera ke through | Native log storage nahi |

### Simple Example

Prometheus:

```text
CPU Usage = 75%
RAM Usage = 60%
API Requests = 5000
```

Grafana:

In values ko charts, graphs, gauges aur dashboards mein display karega.

---

## 5. Grafana Installation

Grafana ko different ways se install kiya ja sakta hai.

- Docker
- Docker Compose
- Linux package manager
- Kubernetes
- Grafana Cloud

### Docker Installation

```bash
docker run -d \
  --name grafana \
  -p 3000:3000 \
  grafana/grafana
```

Browser mein open karein:

```text
http://localhost:3000
```

Default login:

```text
Username: admin
Password: admin
```

First login par password change karna hota hai.

Official Docker Documentation:

https://grafana.com/docs/grafana/latest/setup-grafana/installation/docker/

### Docker Compose Installation

Project structure:

```text
monitoring/
│
├── docker-compose.yml
│
└── grafana/
    └── provisioning/
```

`docker-compose.yml`:

```yaml
services:

  grafana:
    image: grafana/grafana
    container_name: grafana

    ports:
      - "3000:3000"

    volumes:
      - grafana_data:/var/lib/grafana

    restart: unless-stopped

volumes:
  grafana_data:
```

Run:

```bash
docker compose up -d
```

Check:

```bash
docker ps
```

Logs:

```bash
docker logs grafana
```

Stop:

```bash
docker compose down
```

---

## 6. Grafana Data Sources

Data Source ka matlab hai wo external system jahan se Grafana data read karti hai.

Grafana multiple data sources support karta hai.

### Popular Data Sources

| Data Source | Purpose |
|---|---|
| Prometheus | Application aur server metrics |
| PostgreSQL | Relational database data |
| MySQL | Relational database data |
| Redis | Cache aur database information |
| Loki | Application logs |
| Elasticsearch | Search aur log analytics |
| InfluxDB | Time-series data |
| Tempo | Distributed tracing |
| CloudWatch | AWS monitoring |
| Azure Monitor | Microsoft Azure monitoring |

Official Documentation:

https://grafana.com/docs/grafana/latest/datasources/

### Prometheus Data Source Add Karna

1. Grafana open karein.
2. Connections section mein jayein.
3. Data Sources open karein.
4. Add data source par click karein.
5. Prometheus select karein.
6. Prometheus URL enter karein.
7. Save & Test karein.

Docker Compose ke same network mein URL:

```text
http://prometheus:9090
```

Agar Prometheus aur Grafana separate Docker networks par hain to network connectivity configure karni hogi.

---

## 7. Grafana Dashboards

Dashboard multiple panels ka collection hota hai.

Aik dashboard mein different types ki information show ki ja sakti hai.

Example:

```text
+------------------------------------------+
|          SERVER MONITORING               |
+------------------------------------------+
|                                          |
|  CPU Usage       RAM Usage    Disk Usage |
|     75%             60%          45%      |
|                                          |
+------------------------------------------+
|                                          |
|          API Requests Per Second         |
|                                          |
|              Line Graph                  |
|                                          |
+------------------------------------------+
|                                          |
|          API Response Time               |
|                                          |
|              Line Graph                  |
|                                          |
+------------------------------------------+
|                                          |
|          Database Connections            |
|                                          |
+------------------------------------------+
```

### Dashboard Create Karna

1. Grafana open karein.
2. Dashboards section mein jayein.
3. New Dashboard select karein.
4. Add Visualization par click karein.
5. Data source select karein.
6. Query enter karein.
7. Visualization type select karein.
8. Dashboard save karein.

---

## 8. Grafana Panels

Panel dashboard ka aik individual visual component hota hai.

Grafana multiple visualization types provide karta hai.

### 1. Time Series

Time ke sath values ka change show karta hai.

Examples:

- CPU usage
- API requests
- Memory usage
- Network traffic

### 2. Stat

Single value display karta hai.

Example:

```text
Total Requests

      15,000
```

### 3. Gauge

Kisi value ko maximum range ke comparison mein show karta hai.

Example:

```text
CPU Usage

       75%
```

### 4. Bar Chart

Different categories ki values compare karta hai.

Example:

```text
GET     5000
POST    2500
PUT     1000
DELETE   500
```

### 5. Table

Structured data rows aur columns mein show karta hai.

### 6. Pie Chart

Different categories ka percentage distribution show karta hai.

### 7. Heatmap

Values ki distribution aur patterns visualize karta hai.

### 8. Logs

Loki jaise log data sources se application logs display karta hai.

### 9. Geomap

Geographical locations aur location-based metrics display karta hai.

Official Visualization Documentation:

https://grafana.com/docs/grafana/latest/visualizations/

---

## 9. Grafana Queries

Grafana data sources ke according different query languages use karta hai.

Examples:

| Data Source | Query Language |
|---|---|
| Prometheus | PromQL |
| PostgreSQL | SQL |
| MySQL | SQL |
| Loki | LogQL |
| InfluxDB | Flux / InfluxQL (configuration par depend karta hai) |
| Elasticsearch | Query DSL / supported query editors |

### Prometheus Query Example

CPU usage:

```promql
100 - (
  avg by (instance) (
    rate(node_cpu_seconds_total{mode="idle"}[5m])
  ) * 100
)
```

Memory usage:

```promql
(
  1 -
  node_memory_MemAvailable_bytes
  /
  node_memory_MemTotal_bytes
) * 100
```

API requests per second:

```promql
sum(
  rate(http_requests_total[5m])
)
```

API error rate:

```promql
sum(rate(http_requests_total{status=~"5.."}[5m]))
/
sum(rate(http_requests_total[5m]))
```

### PostgreSQL Query Example

Agar PostgreSQL data source configured hai to SQL query use kar sakte hain.

```sql
SELECT
    DATE_TRUNC('hour', created_at) AS time,
    COUNT(*) AS total_orders
FROM orders
WHERE $__timeFilter(created_at)
GROUP BY 1
ORDER BY 1;
```

Ye query hourly orders ko time-series format mein display kar sakti hai.

`$__timeFilter` Grafana ka built-in SQL macro hai.

---

## 10. Grafana Variables

Variables dashboard ko dynamic banati hain.

Suppose aapke paas multiple servers hain:

```text
server-1
server-2
server-3
```

Har server ke liye separate dashboard banane ke bajaye variable create kar sakte hain.

Example:

```text
Server: [server-1 ▼]
```

User dropdown se server select karega aur dashboard us server ka data show karega.

### Prometheus Variable Example

Variable query:

```promql
label_values(up, instance)
```

Panel query:

```promql
up{instance="$instance"}
```

Ab dashboard dynamically selected instance ka data show karega.

### Variables Ke Benefits

- Multiple environments monitor karna.
- Multiple servers filter karna.
- Different applications select karna.
- Region-wise metrics display karna.
- Reusable dashboards create karna.

Official Documentation:

https://grafana.com/docs/grafana/latest/dashboards/variables/

---

## 11. Grafana Alerting

Grafana Alerting ki madad se specific conditions ke basis par notifications generate ki ja sakti hain.

Example:

Agar CPU usage 80% se zyada ho jaye to alert generate karein.

### Alerting Workflow

```text
Prometheus Metrics
        |
        v
   Grafana Query
        |
        v
   Alert Condition
        |
        v
   Alert Evaluation
        |
        v
 Notification Policy
        |
   +----+----+
   |         |
   v         v
 Email     Slack
```

### Alert Rule Example

Prometheus query:

```promql
100 - (
  avg by (instance) (
    rate(node_cpu_seconds_total{mode="idle"}[5m])
  ) * 100
)
```

Condition:

```text
WHEN CPU usage > 80
FOR 5 minutes
```

Agar condition continuously 5 minutes tak true rahe to alert fire ho sakta hai.

### Common Alert Examples

| Alert | Condition |
|---|---|
| High CPU | CPU > 80% |
| High Memory | Memory > 85% |
| Disk Almost Full | Disk > 90% |
| API Errors | Error rate > 5% |
| High Latency | Response time > 2 seconds |
| Service Down | Target unavailable |

### Notification Channels

Grafana Alerting mein supported contact points configure kiye ja sakte hain.

Examples:

- Email
- Slack
- Microsoft Teams
- Webhook
- PagerDuty

Official Documentation:

https://grafana.com/docs/grafana/latest/alerting/

---

## 12. Grafana Loki

Loki aik log aggregation system hai jo Grafana ecosystem ka part hai.

Iska purpose applications aur infrastructure ke logs collect, store aur query karna hai.

Example application logs:

```text
INFO: Server started
INFO: Database connected
ERROR: Payment failed
WARN: High memory usage
```

Loki in logs ko store aur query karne ke liye use hota hai.

Grafana Loki ko visualize kar sakta hai.

### Loki Architecture

```text
Node.js Application
        |
        v
    Application Logs
        |
        v
      Promtail /
    Grafana Alloy
        |
        v
       Loki
        |
        v
      Grafana
        |
        v
    Logs Dashboard
```

Note: Grafana Alloy aik modern telemetry collector hai. Promtail ko deprecation ke baad new deployments mein Alloy consider karna chahiye.

Official Documentation:

https://grafana.com/docs/loki/latest/

---

## 13. Grafana Tempo

Tempo distributed tracing backend hai.

Distributed tracing ka purpose request ka complete journey track karna hota hai.

Suppose user application mein order create karta hai.

Request multiple services se guzarti hai:

```text
Frontend
   |
   v
API Gateway
   |
   v
Order Service
   |
   v
Payment Service
   |
   v
Database
```

Agar request slow hai to Tempo ki madad se identify kar sakte hain ke delay kis service mein aa raha hai.

Tempo OpenTelemetry traces ko store aur query karne ke liye use ho sakta hai.

Official Documentation:

https://grafana.com/docs/tempo/latest/

---

## 14. Grafana Plugins

Grafana plugins additional capabilities provide karte hain.

Common plugin categories:

### Data Source Plugins

External data sources connect karne ke liye.

### Panel Plugins

Additional visualizations ke liye.

### App Plugins

Additional application-level features ke liye.

### Plugin Examples

- Prometheus data source
- PostgreSQL data source
- MySQL data source
- Elasticsearch data source
- JSON API data source

Plugin installation:

```bash
grafana-cli plugins install PLUGIN_ID
```

Container installations mein plugin provisioning ya environment configuration bhi use ki ja sakti hai.

Official Plugin Catalog:

https://grafana.com/grafana/plugins/

---

## 15. Grafana Provisioning

Provisioning ka matlab hai Grafana ki configuration ko files ke through automatically manage karna.

Iska faida ye hai ke manually dashboard aur data source create karne ki zaroorat nahi rehti.

Aap configuration files ke through:

- Data sources configure kar sakte hain.
- Dashboards automatically load kar sakte hain.
- Alert rules provision kar sakte hain.
- Notification contact points configure kar sakte hain.

### Project Structure

```text
monitoring/
│
├── docker-compose.yml
│
└── grafana/
    │
    └── provisioning/
        │
        ├── datasources/
        │   └── prometheus.yml
        │
        └── dashboards/
            ├── dashboard.yml
            └── server-dashboard.json
```

### Data Source Provisioning

`prometheus.yml`:

```yaml
apiVersion: 1

datasources:

  - name: Prometheus
    type: prometheus
    access: proxy
    url: http://prometheus:9090
    isDefault: true
    editable: true
```

### Dashboard Provisioning

`dashboard.yml`:

```yaml
apiVersion: 1

providers:

  - name: default
    orgId: 1
    folder: Monitoring
    type: file

    options:
      path: /var/lib/grafana/dashboards
```

Is configuration ke through Grafana dashboard JSON files load kar sakta hai.

Official Provisioning Documentation:

https://grafana.com/docs/grafana/latest/administration/provisioning/

---

## 16. Grafana API

Grafana HTTP API provide karta hai jiske through programmatically dashboards aur doosri resources manage ki ja sakti hain.

Common use cases:

- Dashboard create karna.
- Dashboard update karna.
- Dashboard retrieve karna.
- Folders manage karna.
- Data sources manage karna.
- Alerting resources manage karna.

### Example: List Dashboards

```bash
curl -H "Authorization: Bearer YOUR_TOKEN" \
  http://localhost:3000/api/search
```

### Example: Get Dashboard

```bash
curl -H "Authorization: Bearer YOUR_TOKEN" \
  http://localhost:3000/api/dashboards/uid/DASHBOARD_UID
```

API tokens ko secure environment variables mein store karein.

Official API Documentation:

https://grafana.com/docs/grafana/latest/developer-resources/api-reference/http-api/

---

## 17. Grafana With Docker Compose

Production-style local monitoring stack mein Grafana aur Prometheus ko aik Docker network par run kar sakte hain.

### Project Structure

```text
monitoring/
│
├── docker-compose.yml
│
├── prometheus/
│   └── prometheus.yml
│
└── grafana/
    └── provisioning/
        └── datasources/
            └── prometheus.yml
```

### docker-compose.yml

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

  grafana:
    image: grafana/grafana
    container_name: grafana

    ports:
      - "3000:3000"

    volumes:
      - grafana_data:/var/lib/grafana
      - ./grafana/provisioning:/etc/grafana/provisioning

    depends_on:
      - prometheus

    restart: unless-stopped

volumes:
  prometheus_data:
  grafana_data:
```

### prometheus/prometheus.yml

```yaml
global:
  scrape_interval: 15s

scrape_configs:

  - job_name: prometheus

    static_configs:
      - targets:
          - prometheus:9090
```

### grafana/provisioning/datasources/prometheus.yml

```yaml
apiVersion: 1

datasources:

  - name: Prometheus
    type: prometheus
    access: proxy
    url: http://prometheus:9090
    isDefault: true
```

Run:

```bash
docker compose up -d
```

Open:

```text
Prometheus: http://localhost:9090

Grafana: http://localhost:3000
```

Ab Grafana mein Prometheus data source automatically configure ho jayega.

---

## 18. Grafana With Node.js Application

Agar aap Node.js backend build kar rahe hain to complete monitoring stack kuch is tarah ho sakti hai:

```text
Node.js API
    |
    v
prom-client
    |
    v
/metrics
    |
    v
Prometheus
    |
    v
Grafana
    |
    v
Monitoring Dashboard
```

Node.js application mein `prom-client` library metrics expose karegi.

Installation:

```bash
npm install prom-client
```

Metrics endpoint:

```javascript
const client = require("prom-client");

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
```

Metrics endpoint:

```javascript
app.get("/metrics", async (req, res) => {
  res.set("Content-Type", register.contentType);

  res.end(await register.metrics());
});
```

Prometheus configuration:

```yaml
scrape_configs:

  - job_name: node-api

    static_configs:
      - targets:
          - "node-api:3000"
```

Grafana mein Prometheus data source configure karein aur PromQL queries ke through metrics visualize karein.

---

## 19. Grafana With PostgreSQL

Grafana PostgreSQL ko direct data source ke tor par bhi connect kar sakta hai.

Iska matlab hai ke aap SQL queries ke through business data visualize kar sakte hain.

Example:

Aapki e-commerce application mein orders table hai.

```sql
CREATE TABLE orders (
    id SERIAL PRIMARY KEY,
    total_amount DECIMAL(10,2),
    status VARCHAR(50),
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

### Daily Orders

```sql
SELECT
    DATE_TRUNC('day', created_at) AS time,
    COUNT(*) AS total_orders
FROM orders
WHERE $__timeFilter(created_at)
GROUP BY 1
ORDER BY 1;
```

### Total Revenue

```sql
SELECT
    DATE_TRUNC('day', created_at) AS time,
    SUM(total_amount) AS revenue
FROM orders
WHERE status = 'completed'
AND $__timeFilter(created_at)
GROUP BY 1
ORDER BY 1;
```

### Orders By Status

```sql
SELECT
    status,
    COUNT(*) AS total_orders
FROM orders
GROUP BY status;
```

In queries se aap business dashboards create kar sakte hain.

**Important:** PostgreSQL ko direct Grafana data source banane ka matlab ye nahi ke Grafana automatically database ki health metrics bhi collect karega. Database performance monitoring ke liye PostgreSQL Exporter bhi use kiya ja sakta hai.

---

## 20. Grafana Cloud

Grafana Cloud aik managed observability platform hai.

Is mein aapko apna complete monitoring infrastructure manually maintain karne ki zaroorat kam ho jati hai.

Grafana Cloud services:

- Hosted Grafana
- Prometheus-compatible metrics
- Loki-based logs
- Tempo-based tracing
- Alerting
- Integrations
- Dashboards

Official Website:

https://grafana.com/products/cloud/

Self-hosted Grafana aur Grafana Cloud mein main difference infrastructure management ka hai.

Self-hosted:

Aap server, storage, upgrades aur backups manage karte hain.

Grafana Cloud:

Managed platform infrastructure ka bohat saara operational work handle karta hai.

---

## 21. Grafana Security

Production environment mein Grafana ko secure rakhna bohat important hai.

### Important Security Practices

1. Default admin password change karein.
2. Strong authentication use karein.
3. HTTPS configure karein.
4. Public access restrict karein.
5. Role-based access control configure karein.
6. API tokens secure rakhein.
7. Least-privilege permissions use karein.
8. Sensitive information dashboards mein expose na karein.
9. Plugins sirf trusted sources se install karein.
10. Grafana regularly update karein.
11. Database credentials secure rakhein.
12. Dashboard permissions properly configure karein.

### Environment Variables

Docker environment mein admin credentials configure kar sakte hain:

```yaml
environment:
  GF_SECURITY_ADMIN_USER: admin
  GF_SECURITY_ADMIN_PASSWORD: ${GRAFANA_ADMIN_PASSWORD}
```

`.env`:

```env
GRAFANA_ADMIN_PASSWORD=your-strong-password
```

`.env` file ko Git repository mein commit na karein.

---

## 22. Grafana vs Other Visualization Tools

| Tool | Main Purpose |
|---|---|
| Grafana | Monitoring dashboards and observability |
| Kibana | Elasticsearch data visualization |
| Metabase | Business intelligence and analytics |
| Apache Superset | Business intelligence |
| Power BI | Business reporting and analytics |
| Tableau | Data visualization and analytics |

Grafana infrastructure aur application monitoring ke liye particularly useful hai.

Metabase, Power BI aur Tableau business analytics ke liye zyada commonly use hote hain.

---

## 23. Recommended Grafana Project Structure

Aik professional monitoring project ko is tarah organize kar sakte hain:

```text
monitoring/
│
├── docker-compose.yml
│
├── prometheus/
│   ├── prometheus.yml
│   └── alerts.yml
│
├── grafana/
│   │
│   ├── provisioning/
│   │   ├── datasources/
│   │   │   └── prometheus.yml
│   │   │
│   │   └── dashboards/
│   │       └── dashboard.yml
│   │
│   └── dashboards/
│       ├── server-dashboard.json
│       ├── api-dashboard.json
│       └── database-dashboard.json
│
└── README.md
```

### Recommended Dashboards

**1. Server Dashboard**

- CPU usage
- RAM usage
- Disk usage
- Network traffic
- System load

**2. API Dashboard**

- Total requests
- Requests per second
- Response time
- Error rate
- HTTP status codes

**3. Database Dashboard**

- Active connections
- Transactions
- Database size
- Query performance
- Locks

**4. Redis Dashboard**

- Memory usage
- Connected clients
- Cache hits
- Cache misses
- Commands per second

---

## 24. Common Grafana Problems

### Problem 1: No Data Available

Possible reasons:

- Data source URL incorrect hai.
- Prometheus target down hai.
- Query incorrect hai.
- Selected time range mein data available nahi.
- Docker network issue hai.

Check:

```text
Connections → Data Sources → Save & Test
```

### Problem 2: Grafana Container Restart Ho Raha Hai

Logs check karein:

```bash
docker logs grafana
```

Possible reasons:

- Permission issue
- Invalid configuration
- Storage problem
- Plugin loading error

### Problem 3: Dashboard Load Nahi Ho Raha

Possible reasons:

- Incorrect dashboard JSON
- Missing data source
- Invalid query
- Provisioning configuration issue

### Problem 4: Slow Dashboard

Possible reasons:

- Complex queries
- Too many panels
- Large time range
- High-cardinality metrics
- Slow data source

Solution:

- Queries optimize karein.
- Panel count reasonable rakhein.
- Recording rules use karein.
- Dashboard refresh interval optimize karein.
- Appropriate data retention configure karein.

---

## 25. Learning Roadmap

Grafana ko properly learn karne ke liye ye sequence follow karein.

### Beginner Level

- Grafana introduction
- Installation
- Grafana UI
- Data sources
- Dashboards
- Panels
- Time Series
- Stat
- Gauge
- Tables

### Intermediate Level

- Prometheus integration
- PromQL basics
- PostgreSQL integration
- Dashboard variables
- Dashboard templates
- Alerting
- Notification policies
- Dashboard provisioning
- Grafana API

### Advanced Level

- Loki
- Tempo
- OpenTelemetry
- Grafana Alloy
- Advanced alerting
- RBAC
- Multi-tenant monitoring
- High availability
- Grafana Cloud
- Kubernetes monitoring
- Dashboard optimization
- Production observability

---

## 26. Practical Projects

### Project 1: Linux Server Monitoring

Grafana aur Prometheus configure karein.

Monitor:

- CPU
- RAM
- Disk
- Network
- Uptime

### Project 2: Node.js API Monitoring

Node.js application mein `prom-client` integrate karein.

Monitor:

- HTTP requests
- Response time
- Error rate
- Active connections

### Project 3: PostgreSQL Dashboard

PostgreSQL ko Grafana data source ke sath connect karein.

Display:

- Daily orders
- Total revenue
- Orders by status
- Monthly sales

### Project 4: Redis Monitoring

Redis Exporter configure karein.

Monitor:

- Memory
- Cache hits
- Cache misses
- Connected clients

### Project 5: Complete Observability Stack

Docker Compose ke through ye services configure karein:

```text
Prometheus
Grafana
Node Exporter
PostgreSQL Exporter
Redis Exporter
Loki
Grafana Alloy
Tempo
Alertmanager
```

Aik complete dashboard banayein jo application, infrastructure, logs aur traces monitor kare.

---

## 27. Official Documentation and Resources

| Resource | Link |
|---|---|
| Grafana Website | https://grafana.com/ |
| Grafana Documentation | https://grafana.com/docs/grafana/latest/ |
| Installation | https://grafana.com/docs/grafana/latest/setup-grafana/installation/ |
| Docker Installation | https://grafana.com/docs/grafana/latest/setup-grafana/installation/docker/ |
| Data Sources | https://grafana.com/docs/grafana/latest/datasources/ |
| Dashboards | https://grafana.com/docs/grafana/latest/dashboards/ |
| Visualizations | https://grafana.com/docs/grafana/latest/visualizations/ |
| Variables | https://grafana.com/docs/grafana/latest/dashboards/variables/ |
| Alerting | https://grafana.com/docs/grafana/latest/alerting/ |
| Provisioning | https://grafana.com/docs/grafana/latest/administration/provisioning/ |
| Grafana API | https://grafana.com/docs/grafana/latest/developer-resources/api-reference/http-api/ |
| Grafana Loki | https://grafana.com/docs/loki/latest/ |
| Grafana Tempo | https://grafana.com/docs/tempo/latest/ |
| Grafana GitHub | https://github.com/grafana/grafana |

---

## 28. Final Summary

Grafana aik powerful visualization aur observability platform hai jo different data sources ko connect karke monitoring dashboards create karne mein help karta hai.

Iske important components:

- Grafana Server: Main dashboard application.
- Data Sources: External data providers.
- Dashboards: Monitoring screens.
- Panels: Charts, graphs, tables aur gauges.
- Variables: Dynamic filtering.
- Alerting: Notifications aur alert rules.
- Plugins: Additional integrations.
- Loki: Log aggregation.
- Tempo: Distributed tracing.

**Recommended Learning Practice:**

Sab se pehle Grafana ko Prometheus ke sath connect karein. Phir Node Exporter install karke apne Ubuntu VPS ka CPU, RAM aur disk usage dashboard par show karein. Uske baad apni Node.js/Hono API aur PostgreSQL ke metrics integrate karein.