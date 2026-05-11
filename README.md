# ETL-Agent

This repository contains a reusable expert agent definition for data engineering work that depends on trustworthy research, careful validation, scalable ETL design, and maintainable documentation.

## What is included

- `agents/data-engineer-agent-expert.md`: the main expert agent prompt
- `playbooks/research-and-validation.md`: a repeatable process for validating claims, vendors, datasets, and designs
- `playbooks/scalable-etl-delivery.md`: a delivery playbook for production-grade ETL and ELT systems
- `knowledge-base/best-practices.md`: a starter knowledge base for data engineering standards and practices
- `templates/etl-design-template.md`: a template for designing a pipeline for a specific use case
- `templates/source-validation-checklist.md`: a checklist for validating sources, assumptions, and reliability
- `examples/example-requests.md`: realistic prompt examples for using the agent
- `quickstart.md`: a short setup and usage guide

## Recommended uses

Use this agent when you want help with:

- researching datasets, tools, vendors, standards, or architecture choices
- validating the reliability of information before making engineering decisions
- designing scalable ETL or ELT pipelines for batch, streaming, or hybrid workloads
- documenting operational knowledge, runbooks, standards, and best practices
- reviewing data platform plans for correctness, maintainability, and risk

## How to use

You can copy the main agent prompt into your preferred agent framework, or adapt it into a system prompt for an internal tool.

Start with:

1. `agents/data-engineer-agent-expert.md`
2. `templates/etl-design-template.md` for a concrete use case
3. `templates/source-validation-checklist.md` when facts or claims need evidence

## Expected outputs

This agent is designed to produce:

- evidence-based recommendations with explicit confidence levels
- scalable ETL architecture proposals with data quality, lineage, and observability built in
- implementation plans with tradeoffs, risks, and validation steps
- concise but maintainable documentation that can be added to a team knowledge base
