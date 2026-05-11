# Data Engineering Best Practices

This page is a starter knowledge base for reliable, scalable data engineering.

## Research and validation

- Verify high-impact technical claims before committing architecture or vendor choices.
- Prefer primary sources and direct tests over derivative summaries.
- Record confidence levels when evidence is incomplete.
- Document assumptions next to decisions so they can be revisited.

## Pipeline design

- Design every pipeline for reruns, partial failure, and backfill from the start.
- Keep raw data immutable when possible so transformations can be replayed.
- Prefer incremental processing with clear watermarks and recovery boundaries.
- Make business keys, deduplication rules, and deletion semantics explicit.

## Data quality

- Treat freshness, completeness, uniqueness, and validity as required checks, not optional extras.
- Add data quality assertions at each meaningful boundary, especially after ingestion and after business-critical transforms.
- Fail loudly for correctness issues that would mislead downstream consumers.

## Scalability

- Partition data according to real query and load patterns, not generic defaults.
- Separate storage, compute, and orchestration concerns where it improves flexibility.
- Benchmark expensive transforms before scale makes them painful.
- Plan for schema drift and growth in source variety early.

## Observability

- Capture run metadata, lineage, input versions, and error context for every pipeline.
- Alert on symptoms that matter to consumers, not just job failure.
- Track leading indicators such as freshness lag, retry volume, and anomaly rates.

## Governance and security

- Enforce least-privilege access for pipelines, storage, and orchestration systems.
- Classify sensitive data and define handling rules before broad distribution.
- Preserve auditability for schema changes, access changes, and production deployments.

## Documentation

- Every production pipeline should have an owner, SLA, dependency map, and recovery steps.
- Record why a design was chosen and what conditions would justify changing it.
- Keep runbooks short enough for incident use and detailed enough for a new engineer to follow.

## Operational readiness checklist

- Source extraction method documented
- Incremental strategy documented
- Data quality checks defined
- Retry and failure policy defined
- Backfill method tested
- Alerting and dashboards defined
- Ownership and support path assigned
- Cost assumptions reviewed
- Security and access model reviewed
- Consumer expectations documented
