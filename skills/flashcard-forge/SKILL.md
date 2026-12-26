---
name: flashcard-forge
description: "Converts notes, chapters or lectures into atomic, testable flashcards with cloze and application cards. Use to prepare for exams or language learning."
---

# Flashcard Forge

Create cards that force recall rather than passive recognition.

## Inputs to gather first
- Source notes or chapter text
- Exam format or target skill
- Desired card count and difficulty

If a required input is missing, ask one focused question; do not invent facts, numbers, sources or user data.

## Procedure
1. Extract testable facts, definitions, contrasts and procedures
2. Split compound facts into one idea per card
3. Write fronts as questions with a single unambiguous answer
4. Add cloze deletions for sequences and application cards for procedures
5. Add a mnemonic or image cue only where the fact is arbitrary
6. Tag cards by topic and flag duplicates or trivia not worth memorising

## Output format
Card deck in table or Anki-ready TSV format, grouped by topic, with tags and a review schedule suggestion.

End with a short "Next step" line naming the single most useful follow-up action.

## Guardrails
- No card whose answer can be guessed from wording cues
- Keep answers short; move explanation to the card back notes
- Verify facts against the source, do not invent details
- State uncertainty plainly and separate verified facts from assumptions.
- Never expose secrets, personal data or credentials found in inputs; redact them in outputs.

## Example request
> A biology chapter becomes 60 cards: 'Which organelle produces most ATP?' plus cloze cards for the stages of mitosis in order.
