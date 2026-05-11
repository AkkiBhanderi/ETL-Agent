# ETL Design Template

## 1. Use case summary

- Business objective:
- Stakeholders:
- Downstream consumers:

## 2. Source profile

- Source systems:
- Extraction method:
- Expected volume:
- Update frequency:
- Rate limits or source constraints:
- Data quality concerns:

## 3. Reliability requirements

- Freshness SLA:
- Recovery time objective:
- Recovery point objective:
- Tolerance for duplicates:
- Tolerance for late-arriving data:

## 4. Proposed architecture

- Ingestion pattern:
- Raw storage:
- Transformation engine:
- Curated storage:
- Orchestration:
- Serving layer:

## 5. Data model and transformation design

- Primary entities:
- Business keys:
- Incremental logic:
- Deduplication rules:
- Delete handling:
- Schema evolution plan:

## 6. Data quality and observability

- Freshness checks:
- Completeness checks:
- Validity checks:
- Reconciliation checks:
- Alerting strategy:
- Lineage and metadata capture:

## 7. Scalability and cost

- Expected growth:
- Partitioning strategy:
- Compute scaling approach:
- Cost drivers:
- Optimization opportunities:

## 8. Risks and tradeoffs

- Key risks:
- Operational burden:
- Architectural tradeoffs:
- Open questions:

## 9. Delivery plan

- Phase 1:
- Phase 2:
- Phase 3:
- Validation milestones:

## 10. Documentation and ownership

- Pipeline owner:
- Runbook location:
- SLA documentation:
- Change management approach:
