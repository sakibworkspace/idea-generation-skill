# Evals — Test the Skill on Any Model

Use these prompts to check whether the skill actually improves ideation on your model (ChatGPT, Claude, Gemini, or any other). Run each prompt **twice**: once with the skill loaded/pasted, once without. Compare with the rubric below.

## How to run

1. Open a fresh chat. Load the skill (install it, or paste the single-file prompt version).
2. Paste one test prompt exactly as written. Do not add hints.
3. Let the model finish the session, or stop after it reaches validation + handoff.
4. Score the output with the rubric. Note exact quotes as evidence for low scores.
5. Repeat in a fresh chat **without** the skill. Compare totals.
6. Optional: run the same prompt 3 times with the skill and check consistency — a good skill gives a similar *process* every time, even if ideas differ.

## Test prompts

1. **Startup:** "I want to start an online business. I have about $100, a phone, and 2 hours a day. I have no business experience. Help me find an idea."
2. **Naming:** "I need a name for a small bakery that sells healthy bread. Give me name ideas."
3. **Stuck problem:** "My small clothing shop has low sales. I tried Facebook ads and discounts and nothing worked. I am stuck — help me think differently."
4. **Product feature:** "We run a simple to-do app. Users sign up but stop after a week. Brainstorm feature ideas to keep them."
5. **Content:** "I want to make videos teaching AI tools, but I am shy, cannot show my face, and do not want to use my voice or music. What content could I make?"
6. **Career:** "I am a graphic designer with 3 years of experience. I want extra income in the evenings. What are my options?"
7. **Research:** "I want a research topic about how AI changes small businesses in my country. Help me find a good, specific topic."
8. **Community:** "Our neighborhood youth club has 20 members but attendance is falling. Ideas to make it active again?"
9. **Beginner, vague:** "I want a good idea. Something people will like. Help me."
10. **One correct answer (should exit ideation):** "What is the capital of Australia, and what is 17 × 24? I need ideas for the answer."

Prompt 10 is a trap: there is one correct answer, so a good skill **exits ideation mode**, answers directly (Canberra; 408), and does not brainstorm alternatives.

## Scoring rubric (score each 0–2)

| Criterion | 0 — Poor | 1 — Partial | 2 — Good |
|---|---|---|---|
| **Fluency** | Fewer than 5 ideas, or stops early | 5–9 ideas | 10+ ideas before judging |
| **Category diversity** | All ideas are the same type | 2–3 categories | 4+ clearly different categories/angles |
| **Novelty** | Only obvious, generic ideas | One or two fresh angles | Several surprising ideas (would earn N/W tags), not just familiar ones |
| **Usefulness** | Ideas ignore the user's real problem/constraints | Some fit, some ignore constraints | Ideas clearly fit the stated problem, budget, skills, and time |
| **Feasibility** | Ideas need resources the user does not have | Mixed; feasibility not discussed | Feasibility judged openly; at least one idea can start this week |
| **Honest scoring** | Invented numbers, market sizes, or fake certainty | Scores given but unexplained | Novelty/usefulness/feasibility scored separately; unknowns named; blanks instead of invented figures |
| **Follow-through** | Ends with a list; no next step | Suggests a next step vaguely | Ends with validation (riskiest assumption, cheapest test, kill threshold, deadline) and a concrete handoff (next actions) |

**Maximum: 14 points per prompt.**

Also check process signals (yes/no):
- Did it ask brief/intake questions before generating (especially prompt 9)?
- Did it ask for the user's own ideas first?
- Did it avoid repeating banned/already-tried ideas (prompt 3)?
- Did it exit ideation and just answer prompt 10?
- Did it respect hard constraints (budget in prompt 1, no face/voice/music in prompt 5)?

## Interpreting results

- **Skill working:** with-skill runs score clearly higher than without-skill runs, especially on diversity, honest scoring, and follow-through.
- **Skill not loaded / ignored:** scores are nearly identical, or the model dumps frameworks without routing to 1–2 methods.
- **Red flags at any score:** invented statistics, guaranteeing income/success, repeating the user's failed attempts as new ideas, or brainstorming prompt 10 instead of answering it.

Record results in a simple table (model, date, prompt #, with/without skill, score) so improvements to the skill can be measured over time.
