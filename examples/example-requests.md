# Example Requests

Use these prompts to exercise the agent on realistic data engineering tasks.

## Research and validation

Evaluate whether our planned ingestion approach for Salesforce and Stripe is reliable enough for hourly finance reporting. Validate the assumptions behind API limits, incremental extraction support, delete handling, and replay capability. Separate verified facts from assumptions and provide a confidence rating for each major claim.

## Batch ETL design

Design a scalable ETL pipeline for daily order, customer, and refund data flowing from PostgreSQL into a cloud warehouse for BI dashboards. Include ingestion, raw and curated layers, transformation logic, data quality checks, lineage, alerting, and backfill strategy. Document the major tradeoffs and operational risks.

## Streaming design

Design a near-real-time data pipeline for clickstream events used by both analytics dashboards and feature engineering. Explain the ingestion pattern, partitioning, deduplication, late-event handling, replay strategy, and observability model. Include how the design scales as event volume grows 10x.

## Knowledge base generation

Create an internal best-practices document for incremental models, schema evolution, and pipeline observability. Make it concise, prescriptive, and suitable for onboarding new data engineers.

## Architecture review

Review this proposed ETL architecture for reliability and scalability. Highlight the top risks, missing controls, weak assumptions, and documentation gaps. Then propose a safer production-ready version.
