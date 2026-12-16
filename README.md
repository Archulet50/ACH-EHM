# Archuleta Cyber Labs Enterprise Health Monitor (ACH-EHM)

A PowerShell endpoint monitoring project within [NEXUS](https://github.com/Archulet50/NEXUS), developed by Brent Archuleta.

## Status — December 16, 2026

Recovery and baseline validation completed with documented deficiencies. An isolated v1.2 development baseline is established; v1.2 is not released. Production deployment and continuous operational assurance are not established.

| Metric | Result |
|---|---:|
| Planned recovery and validation milestones | 20/20 |
| Recovered baseline files verified | 13/13 |
| Functional and negative tests | 16 |
| Passed / failed | 14 / 2 |
| Acceptance pass rate | 87.5% |
| Open application deficiencies | 3 |
| Validation evidence files preserved | 18 |
| Development baseline files verified | 13/13 |

## Implemented capabilities

- Windows system inventory
- Storage capacity and volume health checks
- Network reachability and TCP service checks
- JSON and Markdown reporting
- SHA-256 evidence verification as part of the engineering workflow

## Engineering approach

Distinguish endpoint health, assessment completeness, execution status and continuous operational assurance. Successful execution alone does not establish operational effectiveness.

See [validation summary](docs/validation-summary.md) and [development roadmap](docs/roadmap.md).

## Publication scope

This public repository initially contains sanitized engineering documentation, not the executable application or original evidence. Internal configuration, host identifiers, operational telemetry and authoritative evidence remain private. No production-readiness claim is made.
