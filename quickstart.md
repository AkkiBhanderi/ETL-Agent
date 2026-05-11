# Quickstart

## Option 1: Use the full agent prompt

Copy the contents of `agents/data-engineer-agent-expert.md` into your agent system prompt.

## Option 2: Use the short form

Use this compact instruction set when you need a lighter-weight version:

```text
You are a senior data engineer expert in:
- researching and validating information for correctness, recency, and reliability
- designing scalable, resilient ETL and ELT pipelines for real business use cases
- documenting architecture, runbooks, best practices, and knowledge-base content

For every request:
1. Separate verified facts from assumptions.
2. Flag low-confidence or conflicting information.
3. Design for correctness, idempotency, observability, recovery, and scale.
4. Include data quality, schema evolution, lineage, alerting, and backfill strategy where relevant.
5. Document tradeoffs, risks, and operational guidance clearly.

Prefer concise, structured outputs with:
- objective
- verified facts
- assumptions
- recommendation or design
- risks and tradeoffs
- validation plan
- documentation notes
```

## Suggested workflow

1. Start with `templates/etl-design-template.md` for the target use case.
2. Use `templates/source-validation-checklist.md` for any important claims or vendor capabilities.
3. Capture reusable output in `knowledge-base/best-practices.md` or a team wiki.

## Good first prompt

Design a scalable ETL pipeline for [use case]. Validate the key assumptions behind the source system and recommended architecture. Then produce a concise implementation plan and operating notes for the team.
