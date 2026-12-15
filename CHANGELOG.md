# Changelog

All notable changes to this project are documented here.
The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/)
and the project uses [Semantic Versioning](https://semver.org/).

## [Unreleased]

## [0.6.0] - 2026-11-17

### The story of this release

0.6.0 is the release where the platform became something other people can
pick up and use, not just something that runs on my laptop.

The first five steps built the observability itself: a three-service shop
instrumented with OpenTelemetry, metrics in Prometheus, traces in Tempo, logs
in Loki, all one click apart in Grafana, and SLO alerts that fire on what
customers feel instead of on every blip. Step 5 held all of it to strict
typing, 99% test coverage, security scanning and a full-stack smoke test.

This step asked a different question: **what does a professional repository
need around the code?** The answer became this release:

- **Continuous delivery.** Pushing a version tag runs the tests again, builds
  all five images in parallel, publishes them to GitHub Container Registry
  with an SBOM and build provenance, and creates the release from this
  changelog. No changelog entry, no release: there are no undocumented
  versions.
- **Safe upgrades.** Dependabot proposes new versions every week, and CI,
  including the end-to-end test, decides whether they are safe. The
  OpenTelemetry packages are grouped because they must move together. Since
  this release, that loop has also told me when not to upgrade: Tempo 3 failed
  the end-to-end test, so it stays on 2.x until its config is migrated.
- **Supply-chain hygiene.** Third-party actions are pinned to commit SHAs,
  because a tag can be moved to malicious code and a SHA can't.
- **A front door for people.** Pre-commit hooks run the same checks before a
  commit that CI runs after it. CONTRIBUTING, SECURITY, issue and pull request
  templates, CODEOWNERS, and a README with an architecture diagram that
  renders on GitHub.

**Why it matters to me:** observability is about making a system honest about
itself, and this release does the same for the project. It shows SRE
fundamentals (SLOs, error budgets, burn-rate alerts, runbooks, chaos
scenarios) next to the delivery discipline that keeps them working: shift
left, least privilege, pinned versions, and every release explained.

### Added
- Release workflow: tagging `vX.Y.Z` publishes all images to GitHub Container Registry and creates a GitHub release.
- Dependabot, pre-commit hooks, issue and PR templates, CODEOWNERS, CONTRIBUTING, SECURITY, `.editorconfig`.
- README badges and an architecture diagram.

## [0.5.0] - 2026-11-17

### Added
- CI: ruff, mypy `--strict`, Power of Ten checker, 54 unit tests (99% coverage), pip-audit, gitleaks, config validation, hadolint, shellcheck, full-stack smoke test, CodeQL.

### Changed
- All Python code follows the NASA/JPL Power of Ten rules: bounded loops and memory, validated inputs, checked results, small functions.
- Containers run as a numeric non-root user.

## [0.4.0] - 2026-11-17

### Added
- Checkout SLOs (99% availability, 95% under 250 ms) with multi-window, multi-burn-rate alerts and promtool unit tests.
- Alertmanager, a webhook alert sink, an SLO dashboard, chaos scenarios and runbooks.

## [0.3.0] - 2026-11-17

### Added
- Prometheus, Tempo and Loki backends; Grafana with provisioned data sources, cross-signal links and the Shop overview dashboard.

## [0.2.0] - 2026-11-17

### Added
- OpenTelemetry auto-instrumentation, custom spans and metrics, trace-correlated logs, and an OpenTelemetry Collector.

## [0.1.0] - 2026-11-17

### Added
- Gateway, orders and payments services, a load generator and Docker Compose.

[Unreleased]: https://github.com/MITRAKER/observability-platform/compare/v0.6.0...HEAD
[0.6.0]: https://github.com/MITRAKER/observability-platform/releases/tag/v0.6.0
[0.5.0]: https://github.com/MITRAKER/observability-platform/releases/tag/v0.5.0
[0.4.0]: https://github.com/MITRAKER/observability-platform/releases/tag/v0.4.0
[0.3.0]: https://github.com/MITRAKER/observability-platform/releases/tag/v0.3.0
[0.2.0]: https://github.com/MITRAKER/observability-platform/releases/tag/v0.2.0
[0.1.0]: https://github.com/MITRAKER/observability-platform/releases/tag/v0.1.0
