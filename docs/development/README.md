# Orbit Metrics OpenTelemetry: development

This package adapts bounded `orbit-core` metric snapshots to the OpenTelemetry Metrics SDK. Core
and the provider-neutral `orbit-metrics` API remain independent of exporter and collector choices.

## Local setup and checks

From a workspace checkout containing `orbit-core`, `orbit-metrics`, and this repository:

```bash
python -m pip install -e ../orbit-core -e ../orbit-metrics
python -m pip install -e '.[dev]' build
pytest
ruff check src tests
ruff format --check src tests
mypy
python -m pip install --upgrade 'setuptools>=84.1.0,<85'
pip-audit --skip-editable --progress-spinner off
python -m build
```

Hosted CI runs these checks on CPython 3.11–3.14 and builds wheel and source distributions. Tests
use in-memory metric data and a fake exporter; no collector, credentials, or external telemetry
service is required.

## Change guidance

- Keep OpenTelemetry SDK ownership isolated to the plugin and never register a global
  `MeterProvider`.
- Preserve bounded Core snapshots and series/cardinality constraints. Counters remain monotonic
  cumulative sums, gauges point values, and histograms retain Core count, sum, finite bucket bounds,
  minimum, and maximum.
- Keep trace and span IDs in exemplars, never metric attributes, and retain the Core limit of at
  most four recent exemplars per series.
- Keep exporter failures sanitized and application ownership of exporter construction, endpoints,
  TLS, credentials, and resource configuration explicit.
- Test periodic export, immediate CLI export, shutdown flush, exporter failure, cardinality bounds,
  and exemplar conversion with deterministic data and fakes.
- Update README, architecture, operations, security, and changelog for changes to snapshot cadence,
  data model, bounds, or provider behavior.

## Release readiness

Before publication, align the alpha version and supported CPython 3.11–3.14 range across
`pyproject.toml`, `CHANGELOG.md`, and release notes. Inspect both distributions for the adapter,
plugin, license, typing marker, and dependency metadata. Keep OTLP HTTP and gRPC exporters as
optional extras; Core and `orbit-metrics` remain the capability dependencies, and Core must not
gain global provider setup or a vendor endpoint.

Review conversion semantics and bounds. Confirm monotonic cumulative counters, point gauges,
histogram count/sum/finite bounds/min/max, Core and adapter series limits, and no more than four
recent exemplars per series. Trace and span identifiers belong only in valid exemplars, never
high-cardinality metric attributes. Preserve process-local snapshots and the fact that they reset
on restart; do not imply persistent or distributed aggregation. The CLI export action sends one
bounded snapshot and reports sanitized exporter outcome, which is not collector ingestion.

Record fake exporter and hosted CI evidence separately from OTLP release validation. A live
exporter check should identify SDK/exporter versions, HTTP or gRPC transport, collector version and
configuration, TLS/auth settings, snapshot size/cardinality, exemplar behavior, export cadence,
shutdown flush, and failure/timeout cases exercised. In-memory data and a fake exporter do not
establish backend acceptance or ingestion; state unverified provider behavior explicitly.
