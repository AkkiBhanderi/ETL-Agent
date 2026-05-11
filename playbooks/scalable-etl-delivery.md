# Scalable ETL Delivery Playbook

Use this playbook to design or review a production-grade ETL or ELT pipeline.

## 1. Frame the workload

Capture:

- use case and business outcome
- source systems and extraction method
- data volume, velocity, and variability
- freshness SLA
- downstream consumers
- retention and compliance requirements
- acceptable failure modes and recovery window

## 2. Choose the ingestion strategy

Pick the least fragile option that meets the SLA:

- batch pulls for low-frequency or snapshot sources
- CDC for mutable operational systems
- event streams for low-latency and high-scale systems
- hybrid ingestion when source behavior differs by entity

Validate:

- rate limits
- pagination model
- watermark or cursor support
- replay capability
- source-side deletes
- schema drift behavior

## 3. Design the storage flow

Prefer explicit stages:

1. raw landing
2. standardized or cleaned layer
3. curated consumption layer

For each stage, define:

- data format
- partitioning
- retention
- ownership
- reprocessing rules

## 4. Design transformations

Specify:

- business keys
- incremental logic
- deduplication rules
- SCD handling
- late-arriving data policy
- data quality expectations

Prefer deterministic, idempotent transforms that can be rerun safely.

## 5. Design orchestration and operations

Include:

- dependency management
- retries and timeout policy
- backfill workflow
- alerting thresholds
- run metadata
- lineage capture
- deployment strategy

## 6. Build reliability controls

Minimum checks:

- freshness
- row count anomaly detection
- null and uniqueness checks on key fields
- referential consistency where applicable
- schema change detection
- duplicate detection

## 7. Plan for scale

Review:

- parallelism model
- partition pruning
- compute elasticity
- storage growth
- catalog or metadata scaling
- cost per run and cost per TB

## 8. Document the operating model

Write down:

- owners
- SLAs and SLOs
- incident workflow
- recovery procedures
- approved backfill method
- validation signoff checklist
