# Changelog

All notable changes are listed here. The format follows
[Keep a Changelog](https://keepachangelog.com), and versions follow
[Semantic Versioning](https://semver.org).

## [Unreleased]

### Added

- `ci-traces.yml`, which sends each run of the traced workflows to Grafana
  Cloud as an OpenTelemetry trace.
- `build.yml`, a stand-in workflow to trace.
- The *CI runs* dashboard, `dashboards/ci-runs.json`.
- The *DORA from CI traces* dashboard, `dashboards/dora.json`: deploy
  frequency and a rough change failure rate.
