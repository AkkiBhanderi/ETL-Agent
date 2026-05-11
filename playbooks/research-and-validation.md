# Research And Validation Playbook

Use this playbook whenever a pipeline, vendor, dataset, architecture claim, or engineering recommendation depends on facts that could be wrong, outdated, or incomplete.

## Goal

Reduce the chance of making engineering decisions based on weak evidence.

## Process

### 1. Define the claim to validate

Write the claim as a testable statement.

Examples:

- "The source API supports cursor-based incremental extraction."
- "The warehouse can sustain hourly backfills for 18 months of data."
- "The vendor exposes lineage events through an API."

### 2. Classify impact

Rate the impact if the claim is wrong:

- High: security, compliance, correctness, cost, data loss, or major rework risk
- Medium: productivity, maintainability, or moderate cost impact
- Low: preference, ergonomics, or minor implementation detail

High-impact claims require stronger evidence and should not rely on a single secondary source.

### 3. Rank evidence sources

Use this order when possible:

1. Primary technical documentation
2. Vendor product docs or official API references
3. Standards bodies and formal specifications
4. Direct product experiments or proofs of concept
5. High-quality community writeups
6. Forum posts and anecdotal reports

### 4. Evaluate reliability

For each source, check:

- authority
- recency
- scope relevance
- completeness
- bias
- corroboration from other sources

### 5. Record the result

For each important claim, document:

- claim
- evidence
- confidence level
- unresolved gaps
- action needed to reduce uncertainty

## Confidence scale

- High: confirmed by primary or official sources and consistent across evidence
- Medium: supported by credible evidence but not fully verified in the target environment
- Low: incomplete, indirect, conflicting, or stale evidence

## Anti-patterns

- trusting marketing pages for implementation details
- extrapolating from another company’s scale without matching constraints
- treating community examples as proof of production suitability
- assuming old documentation still applies
- failing to distinguish platform capability from operational readiness

## Deliverable format

When reporting findings, use:

1. Verified claims
2. Uncertain claims
3. Contradictions or gaps
4. Recommendation based on current confidence
5. Next validation step
