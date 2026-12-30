# Changelog

## [Unreleased]

### Security

- Reject nonprintable Unicode in the OpenTelemetry service name.

### Documentation

- Replace workspace checkout commands and current publication-status text in public guides.

## 0.1.0a1

- Add conversion and optional export of Core metric snapshots to the OpenTelemetry Metrics SDK
  data model.
- Preserve exact histogram extrema and bounded trace exemplars without using trace IDs as metric
  attributes.
- Document the supported Python 3.11–3.14 range.
- Serialize periodic, manual, and shutdown exporter operations so cancellation cannot leave a
  blocking export running alongside later exporter calls.
