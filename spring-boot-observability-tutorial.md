# Monitoring a Spring Boot App with Prometheus, Grafana, Loki & Tempo

A complete beginner's guide to setting up metrics, logs, and traces for a Spring Boot application using Docker.

---

## 1. The Big Picture

Before touching any config, it helps to understand **what each tool does** and **how they connect**:

| Tool | What it stores | How data gets there |
|---|---|---|
| **Prometheus** | Metrics (numbers over time — CPU, memory, request counts) | *Pulls* data by scraping your app's `/actuator/prometheus` endpoint on a timer |
| **Grafana** | Nothing itself — it's a dashboard/query layer | *Queries* Prometheus, Loki, and Tempo to draw charts |
| **Loki** | Logs | *Receives* pushed log records (via OTLP, through the Collector) |
| **Tempo** | Traces (the path a request takes through your app) | *Receives* pushed trace spans (via OTLP, through the Collector) |
| **OpenTelemetry (OTel) Collector** | Nothing — it's a relay/router | *Receives* OTLP data from your app, forwards logs → Loki and traces → Tempo |

**Key mental model:**
- **Metrics** = pull-based. Prometheus comes and asks your app "what are your numbers right now?" every few seconds.
- **Logs and traces** = push-based. Your app actively sends them out over the network to the Collector, which routes them onward.

```
                    ┌─────────────────────┐
                    │   Your Spring App   │
                    └──────────┬───────────┘
                               │
              ┌────────────────┴─────────────────┐
              │                                   │
         (Prometheus PULLS)                (App PUSHES via OTLP)
              │                                   │
              ▼                                   ▼
    /actuator/prometheus                 OTel Collector :4318
              │                                   │
              ▼                          ┌────────┴────────┐
        Prometheus                       ▼                 ▼
              │                        Loki              Tempo
              │                     (logs)             (traces)
              └───────────┬─────────────┴─────────────────┘
                          ▼
                       Grafana
                (queries all three, draws dashboards)
```

---

## 2. Spring Boot Side: Dependencies

Add these to your `pom.xml`:

```xml
<!-- Exposes metrics in Prometheus format -->
<dependency>
    <groupId>io.micrometer</groupId>
    <artifactId>micrometer-registry-prometheus</artifactId>
    <scope>runtime</scope>
</dependency>

<!-- Bridges Spring's tracing abstraction to OpenTelemetry -->
<dependency>
    <groupId>io.micrometer</groupId>
    <artifactId>micrometer-tracing-bridge-otel</artifactId>
</dependency>

<!-- Ships traces out over OTLP to the Collector -->
<dependency>
    <groupId>io.opentelemetry</groupId>
    <artifactId>opentelemetry-exporter-otlp</artifactId>
</dependency>

<!-- Lets Log4j2 attach trace context to log lines and export them via OTLP -->
<dependency>
    <groupId>io.opentelemetry.instrumentation</groupId>
    <artifactId>opentelemetry-log4j-appender-2.17</artifactId>
    <version>2.9.0-alpha</version> <!-- check Maven Central for latest -->
</dependency>
```

**What each one does, in plain terms:**
- `micrometer-registry-prometheus` → turns your app's internal stats into a format Prometheus can read at `/actuator/prometheus`.
- `micrometer-tracing-bridge-otel` → makes Spring's built-in tracing actually use OpenTelemetry under the hood.
- `opentelemetry-exporter-otlp` → the "postal service" that sends trace data over the network to the Collector.
- `opentelemetry-log4j-appender-2.17` → does the same thing but for log lines, and tags them with the trace ID that was active when the log was written (this is what lets you jump from "I see an error in this log" to "show me the full request trace that caused it").

---

## 3. Spring Boot Side: Two Files You Need

### 3.1 `log4j2-spring.xml`

Tells Log4j2 to also forward every log line to OpenTelemetry (in addition to console/file):

```xml
<?xml version="1.0" encoding="UTF-8"?>
<Configuration>
    <Appenders>
        <Console name="Console" target="SYSTEM_OUT">
            <PatternLayout pattern="%d{ISO8601} %-5level [%t] %C{1.}: %msg%n%throwable" />
        </Console>

        <RollingFile name="RollingFile"
                     fileName="/home/spring/logs/app.log"
                     filePattern="/home/spring/logs/$${date:yyyy-MM}/app-%d{-dd-MMMM-yyyy}-%i.log.gz">
            <PatternLayout pattern="%d %p %C{1.} [%t] %m%n" />
            <Policies>
                <OnStartupTriggeringPolicy />
                <SizeBasedTriggeringPolicy size="10 MB" />
                <TimeBasedTriggeringPolicy />
            </Policies>
        </RollingFile>

        <!-- This is the piece that ships logs to OpenTelemetry -->
        <OpenTelemetry name="OpenTelemetryAppender"
                       captureMapMessageAttributes="true"
                       captureMarkerAttribute="true"
                       captureContextDataAttributes="*" />
    </Appenders>

    <Loggers>
        <Root level="info">
            <AppenderRef ref="Console" />
            <AppenderRef ref="RollingFile" />
            <AppenderRef ref="OpenTelemetryAppender" />
        </Root>
    </Loggers>
</Configuration>
```

### 3.2 A small Java config class

The XML above registers the appender, but a tiny bean has to "install" it at startup, connecting it to your app's actual `OpenTelemetry` instance:

```java
package com.example.config;

import io.opentelemetry.api.OpenTelemetry;
import io.opentelemetry.instrumentation.log4j.appender.v2_17.OpenTelemetryAppender;
import org.springframework.beans.factory.InitializingBean;
import org.springframework.stereotype.Component;

@Component
class InstallOpenTelemetryAppender implements InitializingBean {

    private final OpenTelemetry openTelemetry;

    InstallOpenTelemetryAppender(OpenTelemetry openTelemetry) {
        this.openTelemetry = openTelemetry;
    }

    @Override
    public void afterPropertiesSet() {
        OpenTelemetryAppender.install(this.openTelemetry);
    }
}
```

### 3.3 `application.yml` — the observability block

```yaml
server:
  address: 0.0.0.0   # IMPORTANT — see the troubleshooting note below
  port: 8080

management:
  endpoints:
    web:
      exposure:
        include: health,info,prometheus,metrics
  endpoint:
    prometheus:
      enabled: true
    health:
      show-details: when-authorized   # don't leak internal details publicly
  metrics:
    export:
      prometheus:
        enabled: true
    tags:
      application: ${spring.application.name}   # tags every metric with your app name
  tracing:
    sampling:
      probability: 0.1   # 0.1 = trace 10% of requests. Use 1.0 for full tracing in dev.
  opentelemetry:
    tracing:
      export:
        otlp:
          endpoint: http://localhost:4318/v1/traces   # your app runs on host, so localhost works
    logging:
      export:
        otlp:
          endpoint: http://localhost:4318/v1/logs
```

> **Why `http://localhost:4318` and not `host.docker.internal:4318`?**
> Because in this setup, your **Spring Boot app runs directly on your machine** (not inside a container), and the Collector's port is published out to your machine via Docker. From your app's point of view, `localhost:4318` is exactly where the Collector is listening. You'd only need `host.docker.internal` if your Spring Boot app were *also* running inside a Docker container and needed to reach the host.

---

## 4. The Docker Side: One Stack, Five Containers

Create a folder (e.g. `observability/`) with these five files.

### 4.1 `docker-compose.yml`

```yaml
services:
  otel-collector:
    image: otel/opentelemetry-collector-contrib:latest
    command: ["--config=/etc/otel-collector-config.yaml"]
    volumes:
      - ./otel-collector-config.yaml:/etc/otel-collector-config.yaml
    ports:
      - "4317:4317"   # OTLP gRPC
      - "4318:4318"   # OTLP HTTP — your app sends traces/logs here
      - "8889:8889"   # collector's own metrics, scraped by Prometheus
    networks:
      - observability

  prometheus:
    image: prom/prometheus:latest
    volumes:
      - ./prometheus.yml:/etc/prometheus/prometheus.yml
    ports:
      - "9090:9090"
    extra_hosts:
      - "host.docker.internal:host-gateway"   # REQUIRED on Linux — see note below
    networks:
      - observability

  loki:
    image: grafana/loki:latest
    ports:
      - "3100:3100"
    networks:
      - observability

  tempo:
    image: grafana/tempo:latest
    command: ["-config.file=/etc/tempo.yaml"]
    volumes:
      - ./tempo.yaml:/etc/tempo.yaml
    ports:
      - "3200:3200"
      - "4319:4318"   # different host port so it doesn't clash with the Collector
    networks:
      - observability

  grafana:
    image: grafana/grafana:latest
    ports:
      - "3000:3000"
    environment:
      - GF_AUTH_ANONYMOUS_ENABLED=true   # skip login for local dev; remove for anything shared
    networks:
      - observability

networks:
  observability:
    driver: bridge
```

> **`extra_hosts: host.docker.internal:host-gateway`** is the single most important line in this file if you're on **native Linux** (not Docker Desktop). Without it, containers have no way to reach services running on your actual machine — you'll get `no such host` errors.

### 4.2 `otel-collector-config.yaml`

The Collector's job is simple: **receive** OTLP data on one door, and **forward** it out three different doors.

```yaml
receivers:
  otlp:
    protocols:
      http:
        endpoint: 0.0.0.0:4318
      grpc:
        endpoint: 0.0.0.0:4317

processors:
  batch:   # groups data before forwarding, more efficient than sending one-by-one

exporters:
  prometheus:
    endpoint: 0.0.0.0:8889
  otlphttp/loki:
    endpoint: http://loki:3100/otlp
  otlphttp/tempo:
    endpoint: http://tempo:4318

service:
  pipelines:
    metrics:
      receivers: [otlp]
      processors: [batch]
      exporters: [prometheus]
    logs:
      receivers: [otlp]
      processors: [batch]
      exporters: [otlphttp/loki]
    traces:
      receivers: [otlp]
      processors: [batch]
      exporters: [otlphttp/tempo]
```

### 4.3 `prometheus.yml`

This tells Prometheus **who to scrape and how often**.

```yaml
scrape_configs:
  - job_name: 'my-spring-app'
    metrics_path: '/actuator/prometheus'
    static_configs:
      - targets: ['host.docker.internal:8080']   # match your app's actual port!

  - job_name: 'otel-collector'
    static_configs:
      - targets: ['otel-collector:8889']
```

> Add one `job_name` block per Spring Boot service you're running, each pointing at its own port.

### 4.4 `tempo.yaml`

```yaml
server:
  http_listen_port: 3200

distributor:
  receivers:
    otlp:
      protocols:
        http:
          endpoint: 0.0.0.0:4318
        grpc:
          endpoint: 0.0.0.0:4317

storage:
  trace:
    backend: local
    local:
      path: /tmp/tempo/traces
    wal:
      path: /tmp/tempo/wal

compactor:
  compaction:
    block_retention: 48h
```

### 4.5 No fifth file needed
Loki and Grafana run fine with their built-in defaults for local development — no extra config file required for them.

---

## 5. Starting the Stack

```bash
cd observability/
sudo docker compose up -d
sudo docker compose ps -a
```

All five containers should show `Up`. If any shows `Exited`, check its logs immediately:
```bash
sudo docker compose logs <service-name> --tail=50
```

---

## 6. Connecting Grafana

1. Open **http://localhost:3000**
2. Go to **Connections → Data sources → Add data source**, and add all three:

| Data source | URL |
|---|---|
| Prometheus | `http://prometheus:9090` |
| Loki | `http://loki:3100` |
| Tempo | `http://tempo:3200` |

   Click **Save & test** on each — you want a green success message.

   > Use the **container name** (`prometheus`, `loki`, `tempo`), not `localhost` — Grafana is asking from *inside* the Docker network, where `localhost` means "Grafana's own container," not your machine.

3. Import ready-made dashboards: **Dashboards → New → Import**, then enter one of these IDs from grafana.com:

| Dashboard | ID | Notes |
|---|---|---|
| JVM (Micrometer) | `4701` | Classic, widely used, works with the direct `/actuator/prometheus` scrape |
| Spring Boot 3.x Statistics | `19004` | Broader Spring Boot overview, same data source |
| Spring Boot Observability | `17175` | Correlates metrics + logs + traces; will ask you to pick Prometheus, Loki, **and** Tempo during import |
| JVM Overview (OpenTelemetry) | `18812` | Expects OTel-style metric names (`process_runtime_jvm_*`); only fills in if metrics are routed through the Collector rather than scraped directly |

   Select your Prometheus (and Loki/Tempo where prompted) data source, then **Import**.

---

## 7. Verifying Each Piece Independently

Don't wait until Grafana looks empty to start debugging — check each layer on its own:

```bash
# 1. Is your app up and exposing metrics?
curl -s http://localhost:8080/actuator/health
curl -s http://localhost:8080/actuator/prometheus | head -10

# 2. Can Prometheus (from inside its container) actually reach your app?
sudo docker exec <prometheus-container-name> wget -qO- http://host.docker.internal:8080/actuator/prometheus | head -5

# 3. Is the Collector alive and accepting OTLP data?
curl -s -o /dev/null -w "%{http_code}\n" http://localhost:4318/v1/traces
# 405 is CORRECT here — it means "endpoint exists, wants POST not GET"

# 4. Is Loki receiving any logs at all?
curl -s "http://localhost:3100/loki/api/v1/labels"

# 5. Is Tempo healthy?
curl -s http://localhost:3200/ready

# 6. Is Grafana itself healthy?
curl -s http://localhost:3000/api/health
```

Also check `http://localhost:9090/targets` in your browser — this page shows every scrape target and, critically, **the exact error message** if a scrape is failing. Always start troubleshooting here.

---

## 8. Common Problems & Fixes (in the order we actually hit them)

| Symptom | Cause | Fix |
|---|---|---|
| `unknown shorthand flag: 'd'` on `docker compose up -d` | Compose V2 plugin not installed | `sudo apt-get install docker-compose-plugin` (needs Docker's official APT repo added first) |
| `Unable to locate package docker-compose-plugin` | Docker's official repo isn't in your APT sources | Add `download.docker.com` repo, then `apt-get update` again |
| `'exporters' unknown type: "loki"` | The `loki` exporter type was renamed/removed in newer Collector builds | Use `otlphttp/loki` pointing at Loki's native OTLP endpoint (`http://loki:3100/otlp`) instead |
| `failed parsing config: ... is a directory` | The config file (e.g. `tempo.yaml`) didn't exist on the host, so Docker silently created an empty **folder** instead of mounting a file | Delete the folder (`rm -rf tempo.yaml`), then actually create the file with real content |
| `field compactor not found in type app.Config` | YAML indentation mistake — a section nested under the wrong parent | Rewrite the file from scratch rather than patching; verify indentation with `cat -A file.yaml` |
| `plugin "bridgea" not found` | Typo in `driver: bridge` (extra letter) | Fix the typo, `docker compose up -d` again |
| `lookup host.docker.internal ... no such host` | On native Linux Docker (not Docker Desktop), this hostname isn't registered automatically | Add `extra_hosts: ["host.docker.internal:host-gateway"]` to the service that needs it |
| `dial tcp ...: connect: connection refused` (after the DNS error is fixed) | DNS now resolves, but nothing is actually listening on that port | Check your app is really running there: `sudo ss -tlnp \| grep <port>`. Also make sure `server.address: 0.0.0.0` is set — an app bound only to `127.0.0.1` refuses connections arriving from Docker's network |
| Prometheus target shows grey **UNKNOWN / never** | Config was just reloaded/restarted; first scrape hasn't happened yet | Wait ~15 seconds (the scrape interval) and refresh |
| Grafana shows nothing at all | Either no data source was added, or no dashboard was imported — Grafana starts completely empty by design | Add data source(s) under **Connections**, then explicitly **Import** a dashboard — nothing appears automatically |
| Dashboard import asks for "Loki data source" | The dashboard has panels that query logs | Add Loki as a data source first (`http://loki:3100`), then retry the import — it'll appear in the dropdown |

---

## 9. Security Note — Please Read This One

While going through this setup, real credentials were visible in plaintext inside `application.yml` files — database passwords, a Gmail app password, a JWT secret, and a Telegram bot token, some as literal defaults inside `${VAR:default}` expressions.

**That syntax is a live fallback** — if the environment variable isn't set, Spring Boot uses the value after the colon automatically. That means the file alone is enough to authenticate as those services, with no other system needed.

Before this file goes anywhere outside your own machine (a git repo, a shared drive, a CI system, a support ticket), please:
1. **Rotate** any credentials that have already been pasted into a chat, screenshot, or shared file — treat them as compromised.
2. Remove hardcoded fallback values from `${VAR:default}` — leave it as `${VAR}` with no default, or supply real secrets only through environment variables, a `.env` file that's git-ignored, or a proper secrets manager (Vault, AWS Secrets Manager, Kubernetes Secrets, Spring Cloud Config with encryption).
3. Double-check `.gitignore` excludes any `application-*.yml` file containing real environment values.

This applies regardless of whether the repo is currently private — assume anything committed today could become exposed later.

---

## 10. Quick Reference — Port Map

| Port | Service | Purpose |
|---|---|---|
| `8080`, `8081`, ... | Your Spring Boot app(s) | Business logic + `/actuator/prometheus` |
| `4317` | OTel Collector | OTLP gRPC intake |
| `4318` | OTel Collector | OTLP HTTP intake (traces + logs from your app) |
| `8889` | OTel Collector | Its own Prometheus-format metrics, scraped by Prometheus |
| `9090` | Prometheus | Web UI + API (`/targets` is your best friend) |
| `3100` | Loki | Log storage + query API |
| `3200` | Tempo | Trace storage + query API |
| `3000` | Grafana | Dashboards |

---

*This guide reflects a working local setup on native Linux Docker. Docker Desktop (Mac/Windows) users can typically skip the `extra_hosts` fix, since `host.docker.internal` resolves automatically there.*
