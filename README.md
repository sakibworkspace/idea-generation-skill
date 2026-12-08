# Idea Generation Skill

**Generate, evaluate, validate and hand off ideas — in any AI,
for any domain, in any language.**

Most "brainstorming" prompts give you a list of similar ideas and
stop. This skill runs a complete, evidence-based process:
frame the goal → capture your ideas first → diverge in routed
rounds that fight sameness → score honestly → design a cheap
validation test → hand off a one-page brief with first steps.

Works for: startup and business ideas, product features, content
and video ideas, research questions, career moves, community
projects, naming, and any "I'm stuck, what are my options?" moment.

## Use it in 10 seconds (any AI chat)

Open [`PROMPT.md`](PROMPT.md), copy everything below the line,
paste it into ChatGPT, Claude, Gemini — any AI chat — and add
your topic. That is the whole setup.

## Install as an agent skill

This repo follows the open [Agent Skills](https://agentskills.io)
standard (`idea-generation/SKILL.md`), so one folder works across
Claude Code, Codex, Cursor, Gemini CLI, Copilot and other clients
that read the standard:

```bash
npx skills add sakibworkspace/idea-generation-skill
```

Or copy the `idea-generation/` folder into your client's skills
directory. Reference files load only when needed, so the skill
stays light until you actually brainstorm.

## Why this one? (honest comparison)

We researched the existing landscape before building. The popular
options are excellent at what they do — but none is a general,
end-to-end idea skill:

| Criterion | superpowers | BMAD | pm-skills | Framework dumps | **This skill** |
|---|---|---|---|---|---|
| General audience (not only code/PM) | ✗ | ~ | ✗ | ✓ | ✓ |
| Routes to 1–2 methods (not all at once) | n/a | ✓ | ~ | ✗ | ✓ |
| Anti-sameness protocol (user-first, banned lists, ordinary personas) | ✗ | ~ | ✗ | ✗ | ✓ |
| Honest scoring (novelty/usefulness/feasibility separate, blanks not invented numbers) | ✗ | ~ | ✓ | ~ | ✓ |
| Validation test + pre-set kill threshold | ✗ | ~ | ✓ | ✗ | ✓ |
| Prior-art check with citations | ✗ | ✓ | ~ | ✗ | ✓ |
| Implementation handoff (any domain) | code only | code only | ~ | ✗ | ✓ |
| Beginner-friendly + multilingual | ✗ | ✗ | ✗ | ✗ | ✓ |
| Single-file paste-in for any chat AI | ✗ | ✗ | ✗ | ~ | ✓ |
| Examples + evals shipped | ~ | ~ | ~ | ✗ | ✓ |

- **obra/superpowers** brainstorming clarifies software intent
  before coding — superb for developers, not idea generation.
- **BMAD-METHOD** brainstorming sits inside a heavy agile
  lifecycle; its stance choice (Facilitator / Partner /
  Ideate-for-me) inspired ours.
- **phuryn/pm-skills** is the closest to end-to-end, but it is
  product-management only and command-centric.
- **Framework-catalog skills** apply 9 frameworks in parallel and
  produce "50+ ideas" — volume theatre, shallow and repetitive.

## The process in brief

0. **Intake** — max 3 questions: goal, constraints, mode
   (Spark / Session / Deep), stance, language. One-paragraph brief.
1. **Your ideas first** — captured before any AI ideas, because
   seeing AI ideas first narrows human thinking.
2. **Diverge in 3 rounds** — volume with category quotas →
   banned-list round (no reused mechanisms) → ordinary personas
   and constraint flips. Methods routed by situation: SCAMPER,
   TRIZ-lite, lateral thinking, morphological, first principles,
   Jobs To Be Done, Blue Ocean, Six Hats, reverse brainstorming.
   No evaluation while diverging.
3. **Mashups** — combine across categories; extract principles
   from wild ideas.
4. **Converge honestly** — cluster, shortlist + wild card +
   parking lot, score novelty / usefulness / feasibility
   separately, blanks where data is missing, Black Hat critique.
5. **Validate** — riskiest assumption, cheapest behavioral test,
   kill threshold set before running, prior-art check with
   citations or an explicit "unverified".
6. **Handoff** — one-page brief, first 3 steps with done-checks,
   and an `ideas.md` session artifact so nothing is lost.

## Evidence behind the design

- AI assistance raises individual creativity but makes outputs
  more similar across people (Doshi & Hauser, *Science Advances*,
  2024; Anderson et al., C&C 2024) — hence the anti-sameness rounds.
- Exposure to AI ideas can reduce a person's own fluency and
  originality (La Scala & Berney, ICIS 2025) — hence user-first
  capture and round-based sharing.
- Structured reasoning and varied ordinary personas counteract
  model fixation and knowledge aggregation (Deng, Brucks &
  Toubia, 2026 preprint) — hence personas and quotas.
- Idea quantity predicts novelty far better than usefulness
  (Kudrowitz & Wallace, MIT) — hence separate scoring, and why
  we never promise "50 ideas = better".

## Repository structure

```
idea-generation-skill/
  PROMPT.md                  # paste into any AI chat
  idea-generation/
    SKILL.md                 # the skill (Agent Skills standard)
    references/
      methods.md             # 10 method cards, when to use each
      scoring.md             # honest scoring, ICE/RICE, risk
      validation.md          # tests, interviews, kill thresholds
      domain-packs.md        # startup, content, research, naming…
    assets/                  # brief, longlist, shortlist,
                             # experiment, decision-log templates
  examples/                  # full sample sessions
  evals/                     # test prompts + scoring rubric
```

## Examples

- [`examples/example-startup.md`](examples/example-startup.md) — from
  "I want a side income" to a validated test.
- [`examples/example-content-creator.md`](examples/example-content-creator.md) —
  a month of video ideas without repeats.
- [`examples/example-stuck-problem.md`](examples/example-stuck-problem.md) —
  breaking fixation on a problem that feels solved-out.

## Contributing

Method cards, domain packs, translations and eval cases are
welcome — see [`CONTRIBUTING.md`](CONTRIBUTING.md).

## License

MIT — see [`LICENSE`](LICENSE). Use it, fork it, ship it.

---

Made by **Mi Sakib** — graphic design, video editing and social
media content. Built so anyone, in any language, can turn a
blank page into a tested idea.
