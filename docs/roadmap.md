# Development roadmap

## Proposed v1.2 acceptance objectives

| Finding | Proposed correction | Acceptance criterion |
|---|---|---|
| EHM-DEF-001 | Mandatory field and type validation | Incomplete or malformed mandatory data cannot be accepted as complete |
| EHM-DEF-002 | Allowed classification validation | Invalid classification values are explicitly rejected or flagged |
| EHM-DEF-003 | Independent completeness reporting | Known severity and missing or uncertain checks are both visible |

All three findings remain open. Retest the existing 16 cases and add targeted schema and regression cases before release. Preserve the authoritative v1.1 baseline and document changes and verification evidence.

Later proposed work: centralized ingestion, scheduling, alerting, Linux coverage, service-level checks, patch and firmware assessment, and recurring assurance. These capabilities are not claimed as implemented.
