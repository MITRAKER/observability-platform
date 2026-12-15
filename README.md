# Observability Platform

[![CI](https://github.com/MITRAKER/observability-platform/actions/workflows/ci.yml/badge.svg)](https://github.com/MITRAKER/observability-platform/actions/workflows/ci.yml)
[![CodeQL](https://github.com/MITRAKER/observability-platform/actions/workflows/codeql.yml/badge.svg)](https://github.com/MITRAKER/observability-platform/actions/workflows/codeql.yml)
[![Release](https://img.shields.io/github/v/release/MITRAKER/observability-platform?sort=semver)](https://github.com/MITRAKER/observability-platform/releases)
[![Python 3.13](https://img.shields.io/badge/python-3.13-blue.svg)](https://www.python.org/)
[![Coverage 99%](https://img.shields.io/badge/coverage-99%25-brightgreen.svg)](LEARNING.md#step-5-professional-code-quality-and-ci)
[![Ruff](https://img.shields.io/endpoint?url=https://raw.githubusercontent.com/astral-sh/ruff/main/assets/badge/v2.json)](https://github.com/astral-sh/ruff)
[![Checked with mypy](https://img.shields.io/badge/mypy-strict-2a6db2.svg)](https://mypy-lang.org/)
[![License: MIT](https://img.shields.io/badge/license-MIT-yellow.svg)](LICENSE)

A production-style observability platform for a microservice shop:
OpenTelemetry instrumentation, metrics in Prometheus, traces in Tempo, logs in
Loki, everything correlated in Grafana, with SLOs, burn-rate alerting, chaos
scenarios, and a CI/CD pipeline held to the NASA/JPL "Power of Ten" coding rules.

![Shop overview dashboard](docs/dashboard.png)

[Watch the 27-second screen recording](docs/demo.mp4) to follow a synthetic
checkout failure from the Grafana dashboard to its Tempo trace and Loki error log.

> **Why it's built this way:** [the story behind the build](#the-story-behind-the-build)
> covers the thinking, the tools I chose and the ones I passed on, and what I learned.

## Highlights

- **Three signals, one click apart:** metric exemplar → trace → logs → back to the trace.
- **Service map discovered from real traffic** by Tempo's metrics generator.
- **SLOs with multi-window, multi-burn-rate alerts** (Google SRE Workbook), unit-tested with `promtool`.
- **Chaos scenarios** (`flaky`, `slow`, `outage`) that make the alerts fire for real.
- **Professional engineering:** strict typing, 99% test coverage, security scanning, config validation, a full-stack e2e test in CI, and automated releases.
- **[LEARNING.md](LEARNING.md):** every design decision explained, step by step, with exercises.

## Architecture

```mermaid
flowchart LR
    user([Load generator]) --> gateway
    subgraph shop[Shop services]
        gateway --> orders --> payments
    end
    gateway & orders & payments -- OTLP --> collector[OpenTelemetry Collector]
    collector -- metrics --> prom[(Prometheus)]
    collector -- traces --> tempo[(Tempo)]
    collector -- logs --> loki[(Loki)]
    tempo -- service graph metrics --> prom
    prom -- alerts --> am[Alertmanager] --> sink[Alert sink / pager]
    grafana[Grafana] --> prom & tempo & loki
```

## Run it

```bash
docker compose up --build
```

| What | Where |
|---|---|
| Grafana (dashboard: Shop > Shop overview) | http://localhost:3000 |
| Prometheus (alerts at /alerts) | http://localhost:9090 |
| Alertmanager | http://localhost:9093 |
| Shop gateway API | http://localhost:8080/docs |
| Payments chaos switch | http://localhost:8082/docs |

Cause an incident and watch the SLO alerts fire:

```bash
./scripts/chaos.sh flaky          # or: slow, outage, healthy
docker compose logs -f alert-sink # the "pager"
```

![SLO dashboard during an incident](docs/slo-dashboard.png)

## Development

```bash
pip install -r requirements-dev.txt
ruff check . && ruff format --check . && pytest --cov
```

See [LEARNING.md, step 5](LEARNING.md#step-5-professional-code-quality-and-ci) for the full list of checks.

## Roadmap

- [x] Step 1: Three services, load generator, Docker Compose
- [x] Step 2: OpenTelemetry instrumentation and Collector
- [x] Step 3: Prometheus, Tempo, Loki and Grafana dashboards
- [x] Step 4: SLOs, burn-rate alerts with unit tests, Alertmanager, chaos scenarios, runbooks
- [x] Step 5: CI (lint, strict types, tests with 99% coverage, security scans, config validation, end-to-end smoke test) and NASA/JPL Power of Ten rules
- [x] Step 6: Release automation (images on GHCR), Dependabot, pre-commit, templates, architecture diagram

See [CHANGELOG.md](CHANGELOG.md) for release notes and [CONTRIBUTING.md](CONTRIBUTING.md) to contribute.

## The story behind the build

### Why I built it

When checkout is slow in a system made of several services, the first
question is "which one?", and the second is "is it bad enough to wake someone
up?". Dashboards full of CPU graphs don't answer either. I built this
platform to learn how a team actually answers them: one request followed
across services, metrics, traces and logs linked to each other, and alerts
that fire on what users feel instead of on every blip.

### How I thought about it

I built it in six steps, each a pull request with a chapter in
[LEARNING.md](LEARNING.md): the shop services, then OpenTelemetry, then the
backends and Grafana, then SLOs and alerting, then CI, then release
automation. Each step ends with "what is missing", which is why the next step
exists.

The shop is deliberately small: gateway, orders, payments. **Three services is
the smallest chain where distributed tracing is worth showing**; with one
program you would never need traces. A healthy system gives flat, boring
graphs, so payments has a chaos switch (error rate and extra delay) and
`scripts/chaos.sh` has `flaky`, `slow` and `outage` scenarios. If I can't
break it on purpose, I can't prove the alerts work.

### The tools I chose, and the ones I didn't

| Need | I chose | I passed on | Why |
|---|---|---|---|
| Instrumentation | OpenTelemetry, mostly auto-instrumentation | A Prometheus client library in each service | OTel is the vendor-neutral standard: instrument once, and the data can go to Prometheus, Datadog or Honeycomb by changing Collector config, not code. Auto-instrumentation gives a span per request and per outgoing call for free; I only added custom spans where business meaning was needed |
| Getting data out | An OpenTelemetry Collector in the middle | Each app sending straight to each backend | Apps know one address. Batching, retries, memory limits and redaction live in one place, and swapping a backend never touches app code |
| Transport | OTLP over HTTP (port 4318) | OTLP over gRPC (4317) | Both work. The HTTP exporter skips the large `grpcio` dependency, so images build faster |
| Metrics | Prometheus | | The industry default, with PromQL and `promtool` to unit-test alert rules |
| Traces | Tempo | | It indexes only the trace ID and a few fields and keeps the rest in cheap storage, so it can keep every trace instead of a sample. Its metrics generator draws the service map from real traffic |
| Logs | Loki | Elasticsearch | Loki indexes labels, not full text, which makes it much cheaper to run. "Prometheus, but for logs" |
| UI | Grafana | | Correlation is the point: metric exemplar to trace to logs and back, one click each |
| Alerting | Multi-window, multi-burn-rate SLO alerts (Google SRE Workbook) | "Error rate above 5%" | A static threshold either pages on every blip or misses a slow, steady problem. Burn rate asks the question that matters: at this pace, will we break our promise? |
| Services | FastAPI | | Short to read, async, validates input from type hints, and has first-class OpenTelemetry support |
| Dashboards | Generated from Python (`tools/gen_*_dashboard.py`) | Hand-edited JSON | 600 lines of JSON are hard to review; the Python that produces them is not |

### Trade-offs I accepted

- **Tempo stays on 2.x for now.** Tempo 3 failed the end-to-end test with the
  current `tempo.yaml`, so I held it back on purpose until the config is
  migrated, instead of merging a green-looking upgrade that broke the stack.
- **Everything runs on one machine with Docker Compose.** It shows the whole
  picture with one command; it is not a production topology.
- **The "pager" is a 60-line webhook receiver.** It stands in for Slack or
  PagerDuty so the alert path can be tested without an account.

### What I learned

- **An alert is a product decision.** Writing down an SLO (99% of checkouts
  succeed, 95% under 250 ms) turns "is it reliable enough?" from an argument
  into a number, and the error budget tells you when to stop shipping and fix.
- **Alerts deserve tests too.** The burn-rate rules are unit-tested with
  `promtool test rules`, and every alert has a runbook entry.
- **Supply chain matters even in a demo.** CodeQL flagged GitHub Actions
  pinned by tag on the first run; they are now pinned by commit SHA, because a
  tag can be moved and a SHA can't.

### Skills this project shows

**Hard skills:** OpenTelemetry (SDK, auto-instrumentation, Collector
pipelines), Prometheus and PromQL, recording rules, SLOs and burn-rate
alerting, Tempo and TraceQL, Loki and LogQL, Grafana provisioning, chaos
engineering, Python 3.13 with FastAPI, Docker Compose, CI/CD with GitHub
Actions (ruff, mypy `--strict`, 99% coverage, pip-audit, gitleaks, hadolint,
shellcheck, a full-stack smoke test), release automation to GitHub Container
Registry with SBOMs and provenance.

**Soft skills:** thinking from the user's side ("what does a customer feel?"
before "what does the CPU do?"), writing runbooks for the person who gets
paged at 3 AM, explaining each decision step by step in LEARNING.md, and
holding back an upgrade when the evidence says it isn't ready.

I built this with Claude Code as a pair programmer. I set the direction, made
the design calls, reviewed every change and held it to the checks above.
