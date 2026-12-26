# Research Skills Steroid

![Research Skills Steroid](assets/hero.svg)

**Learn anything deeply and cite it honestly: ten skills for sources, synthesis, study plans and fact-checking.**

Ten original, ready-to-install skills. Each one is a focused procedure with inputs, steps, an output format and guardrails — not a vague persona prompt. Works in Claude Code as `/skill-name`, and each `skills/<name>/` folder can be uploaded to Claude.ai where custom skills are supported.

## Try it in 30 seconds

```bash
git clone https://github.com/M1000coder/research-skills-steroid.git
cd research-skills-steroid
./install.sh          # copies the 10 skills to ~/.claude/skills
```

Then in Claude Code type e.g. `/source-triangulation-audit` — or just describe the task and let the skill description trigger it.

Project-only install instead: copy `skills/*` into your project's `.claude/skills/`.

## The 10 skills

| Command | Skill | What it does |
|---|---|---|
| `/source-triangulation-audit` | Source Triangulation Audit | Checks a factual claim against independent primary, secondary and data sources, rating agreement and conflicts. Use before publishing a stat, citation or surprising assertion. |
| `/literature-map-builder` | Literature Map Builder | Turns a pile of papers, articles and notes into a thematic map of schools, methods, agreements and gaps. Use at the start of a thesis, review or research project. |
| `/socratic-study-coach` | Socratic Study Coach | Teaches a topic through guided questions, worked mini-examples and retrieval checks instead of lectures. Use when a learner wants to truly understand, not copy answers. |
| `/exam-paper-dissector` | Exam Paper Dissector | Analyses past exam papers to reveal topic weights, question styles and marking traps, then builds a revision plan. Use 2-8 weeks before an exam. |
| `/dataset-story-finder` | Dataset Story Finder | Explores a CSV or table to find defensible patterns, outliers and questions worth charting. Use when handed raw data without a clear hypothesis. |
| `/counterargument-stress-test` | Counterargument Stress Test | Attacks your own thesis with the strongest opposing evidence and steelmanned objections. Use before submitting an essay, proposal or pitch. |
| `/interview-guide-designer` | Interview Guide Designer | Builds non-leading interview guides with warm-ups, core probes and sensitive-topic handling. Use for user research, journalism or qualitative studies. |
| `/concept-bridge-explainer` | Concept Bridge Explainer | Explains a hard concept by bridging from something the learner already knows, then marking where the analogy breaks. Use for teaching technical or abstract ideas. |
| `/research-ethics-checker` | Research Ethics Checker | Reviews a study plan for consent, privacy, harm and bias risks before data collection. Use for surveys, experiments, scraping or human-subject work. |
| `/flashcard-forge` | Flashcard Forge | Converts notes, chapters or lectures into atomic, testable flashcards with cloze and application cards. Use to prepare for exams or language learning. |

## Also inside

- `.claude/agents/research-specialist.md` — a subagent that routes work to these 10 skills.
- `.claude/commands/research.md` — a `/research` command that picks the right skill for your task.
- `.claude-plugin/plugin.json` — plugin manifest for Claude Code plugin installs.
- `index.html` — offline catalog page listing every skill with copy-ready install commands.
- `tests/test.js` — validation suite (frontmatter rules, uniqueness, structure). Run `node tests/test.js`.

## Honest limits

Skills are instructions, not new model abilities or tools. They cannot browse, run code or access accounts unless your Claude setup already can. Quality still depends on the inputs you give; each skill says what it needs and refuses to invent the rest.

Free to use, modify and share. No account, no tracking, no uploads.
