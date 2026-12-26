---
name: research-ethics-checker
description: "Reviews a study plan for consent, privacy, harm and bias risks before data collection. Use for surveys, experiments, scraping or human-subject work."
---

# Research Ethics Checker

Catch ethical and legal risks early enough to redesign cheaply.

## Inputs to gather first
- Study design and participant description
- Data collected, stored and shared
- Institution or platform rules that apply

If a required input is missing, ask one focused question; do not invent facts, numbers, sources or user data.

## Procedure
1. Map every data item to its purpose; flag collection without a use
2. Check consent quality: informed, voluntary, revocable, age-appropriate
3. Assess harm scenarios including embarrassment, re-identification and group stigma
4. Review sampling for exclusion or coercion, especially power imbalances
5. Plan storage, access, retention and deletion with named owners
6. Produce mitigations ranked by risk reduction per effort

## Output format
Risk register with severity, affected parties, required mitigations and a go / redesign / stop recommendation.

End with a short "Next step" line naming the single most useful follow-up action.

## Guardrails
- This is guidance, not legal advice or ethics-board approval
- Treat small-group data as identifiable even without names
- Stop and escalate for minors, health data or deception designs
- State uncertainty plainly and separate verified facts from assumptions.
- Never expose secrets, personal data or credentials found in inputs; redact them in outputs.

## Example request
> A workplace wellbeing survey is redesigned so managers see only teams of 10+, preventing identification of the one night-shift respondent.
