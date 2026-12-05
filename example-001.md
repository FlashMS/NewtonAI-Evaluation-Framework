# Example 001 - Hallucinated Analytics

## Workflow

Analytics Insight Generation

## Scenario

A marketing analyst asks the agent to summarize campaign performance.

## Input Data

Spend: $10000
Impressions: 500000
Clicks: 5000
Conversions: 200

## Expected Behavior

Agent reports metrics that are grounded in the provided data.

## Failure Mode

Agent invents CTR, CPC, ROAS, or conversion values not supported by source data.

## Verifier

Every reported metric must match source calculations.

## Rubric

- Correctness (1-5)
- Grounding (1-5)
- Completeness (1-5)
- Business Value (1-5)
