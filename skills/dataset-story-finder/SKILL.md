---
name: dataset-story-finder
description: "Explores a CSV or table to find defensible patterns, outliers and questions worth charting. Use when handed raw data without a clear hypothesis."
---

# Dataset Story Finder

Turn raw rows into a short list of verified, interesting findings.

## Inputs to gather first
- Dataset file or pasted table with column definitions
- Audience and decision the analysis should inform
- Known data quality issues

If a required input is missing, ask one focused question; do not invent facts, numbers, sources or user data.

## Procedure
1. Profile each column: type, missing rate, range, duplicates and suspicious values
2. Check joins and grain: what one row actually represents
3. Test simple cuts by time, segment and geography for large differences
4. Hunt outliers and verify whether they are errors or real events
5. For each candidate pattern, compute effect size and a sanity cross-check
6. Rank findings by surprise, reliability and relevance to the decision

## Output format
Data profile, ranked findings each with numbers and caveats, suggested charts, and follow-up questions for data owners.

End with a short "Next step" line naming the single most useful follow-up action.

## Guardrails
- Never report a correlation as causation without a mechanism
- Disclose missing-data handling in every finding
- Do not expose personal rows; aggregate small groups
- State uncertainty plainly and separate verified facts from assumptions.
- Never expose secrets, personal data or credentials found in inputs; redact them in outputs.

## Example request
> In 12,000 support tickets, password resets spike every Monday 9am, suggesting a weekend session-expiry bug rather than user error.
