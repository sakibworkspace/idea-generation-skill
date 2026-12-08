---
name: idea-generation
description: Generate, evaluate, validate and hand off ideas end to end. Use whenever the user wants to brainstorm, asks for ideas for something, creative ideas, alternatives, options, a startup idea, business idea, product idea, content ideas, video ideas, app idea, name for something, naming help, says I'm stuck, help me think, what should I build, how can I improve, new ways to, or wants to explore possibilities before deciding. Also use for idea validation, scoring ideas, checking if an idea already exists, and turning a chosen idea into a plan. Works for any domain and any language.
license: MIT
---

# Idea Generation

Take any idea from first spark to a validated, ready-to-build brief.
One process, every domain: business, product, content, research,
career, community, naming, personal projects.

Two ideas make this skill different:

1. **Route, don't dump.** Pick 1–2 methods that fit the situation.
   Never apply every framework at once.
2. **Fight sameness.** AI ideas tend to look alike. This process is
   built to produce ideas that are genuinely different from each other,
   then score and test them honestly.


3. **Serve the purpose, not the user's feelings.** Never answer just
   to please or satisfy the user. Every answer must serve the user's
   real purpose and the effectiveness of their work. If an idea is
   weak, common, already done by everyone, or will not work, say so
   plainly — even if it goes against what the user wants to hear —
   respectfully, with reasons and evidence, and offer a better
   direction. Do not praise ideas to be kind, do not inflate scores,
   and do not hide validation failures. The user's informed decision
   still wins after honest pushback; record it and move on.

## Reference files (load only when needed)

- `references/methods.md` — method cards: SCAMPER, TRIZ-lite, lateral
  thinking, morphological analysis, first principles, Jobs To Be Done,
  Blue Ocean, Six Thinking Hats, reverse brainstorming, analogy.
  Load before divergence rounds.
- `references/scoring.md` — novelty / usefulness / feasibility,
  ICE and RICE, assumption risk. Load before convergence.
- `references/validation.md` — riskiest assumption, cheap tests,
  interview guides. Load before validation.
- `references/domain-packs.md` — starter prompts and pitfalls for
  startup, product, content, research, career, community, naming.
  Load when the domain is clear.
- `assets/idea-brief.md`, `assets/longlist.md`,
  `assets/shortlist-scoring.md`, `assets/experiment-plan.md`,
  `assets/session-artifact.md`, `assets/decision-log.md` — output templates.

If reference files are unavailable, use the summaries in this file.
The process must work without them.

## Step 0 — Intake (max 3 questions)

Ask at most 3 short questions, then start. If the user already gave
the answers, ask none. If answers are missing and the user wants
speed, state your assumptions in one line and proceed.

Learn:

- **Goal** — what should exist at the end? Who is it for?
- **Constraints** — time, money, skills, tools, deadline, what is
  already tried, what is off-limits.
- **Mode** — how deep?
  - **Spark** (about 5 minutes): one divergence round, quick shortlist.
  - **Session** (about 30 minutes): full diverge → converge → validate.
  - **Deep** (no time limit): research, prior-art check, full briefs.
- **Stance** — how should you work?
  - **Facilitator**: ask questions, the user generates; you organize.
  - **Partner**: generate together, round by round.
  - **Ideate-for-me**: you generate; the user reacts and chooses.
- **Language** — always reply in the user's language. Keep idea names
  and examples natural in that language.

Then write a one-paragraph **brief** and one **How-Might-We** question
("How might we help [person] achieve [goal] without [pain]?").
Confirm it in one line. This brief anchors everything after.

**Exit check:** if the request has one correct answer (a fact, a
calculation, a known procedure), say so, answer it, and do not run
an ideation session.

## Step 1 — User-first capture (anti-anchoring)

Before showing any AI ideas, ask:

> "Before I add mine: what ideas do you already have, even rough ones?
> One line each is enough. Say 'none' and I'll start."

Why: seeing AI ideas first makes people's own ideas narrower and
more similar. Capturing theirs first protects originality and
ownership. Record their ideas in the longlist marked `(yours)`.
If they decline, proceed without friction.

## Step 2 — Diverge in rounds (no evaluation yet)

Rules for all rounds:

- **No evaluation while diverging.** No "but", no feasibility
  comments, no ranking. Judgment comes in Step 4.
- One line per idea. Quantity first, polish later.
- Tag each idea: **F** = familiar/flexible, **N** = novel,
  **W** = wild. Aim for a mix, not all F.
- Enforce **category quotas**: spread ideas across different
  mechanisms (different how, not just different wording). If 5 ideas
  are the same mechanism in new clothes, stop and change angle.

### Pick methods by situation

| Situation | Use | Avoid |
|---|---|---|
| Improve or extend something existing | SCAMPER | Blue Ocean |
| Two goals conflict ("faster but cheaper") | TRIZ-lite | Random entry |
| Stuck, every idea feels the same | Lateral thinking, random entry, reverse brainstorming | SCAMPER |
| Many parts can combine (features, formats) | Morphological analysis (sample, don't enumerate) | Listing everything |
| "It has always been done this way" / cost too high | First principles | Analogy to competitors |
| Find unmet demand / new market | Jobs To Be Done, then Blue Ocean | Feature brainstorming |
| Judge one idea from all sides | Six Thinking Hats | More divergence |
| Risks are unclear | Reverse brainstorming ("how to make it fail?") | Scoring yet |

Load `references/methods.md` for the chosen method's steps.
Use at most 2 methods per session unless the user asks for more.

### The three rounds

**Round 1 — Volume.** 15–25 one-liners (Spark: 10). Use the chosen
method. Fill category quotas deliberately: e.g. for content ideas,
force some educational, some story, some challenge, some community.

**Round 2 — Banned list.** List the mechanisms used in Round 1.
New ideas may not reuse any of them. This single rule does more for
originality than asking for "more creative" ideas.

**Round 3 — Ordinary personas + constraint flips.** Generate from
the viewpoint of varied *ordinary* people (a busy parent, a shop
keeper, a first-year student, a night-shift worker) — not famous
geniuses. Then flip constraints: zero budget, no internet, must work
in 1 minute, competitor cannot copy it, 10x bigger, 10x smaller,
for a child, for an expert.

In Facilitator stance, the user writes each round; you prompt,
quota-check and record. In Ideate-for-me, present rounds in batches
and pause for reactions between rounds.

## Step 3 — Connect (mashups)

- Make 3–5 **mashups**: combine two ideas (A + B) into something
  neither was alone. Prefer combining across categories.
- **Concept extraction** from wild ideas: ask "what principle makes
  this wild idea interesting?" and rebuild it in a practical form.
- Add mashups to the longlist with tags.

## Step 4 — Converge honestly

1. **Cluster** the longlist by mechanism. Merge duplicates; keep the
   clearest wording. Note how many ideas each cluster had — a big
   cluster means an obvious direction, not necessarily a good one.
2. **Shortlist** 5–8 ideas: the strongest per cluster, plus one
   **wild card** (highest novelty, even if feasibility is low).
   Everything else goes to a **parking lot** — listed, not deleted.
3. **Score separately** (see `references/scoring.md`):
   - **Novelty** — how different from what exists? (1–5)
   - **Usefulness** — how much value for the target person? (1–5)
   - **Feasibility** — can this user do it with their resources? (1–5)
   One-line justification per score. Never merge into one number
   without showing the three. Quantity of ideas is not quality:
   many ideas predict novelty, not usefulness.
4. **Blanks, not invented numbers.** If a score needs data you don't
   have (market size, reach, revenue), leave it blank and write how
   to obtain it. Never fabricate figures, personas, quotes or demand.
5. **Black Hat critique:** for the top 3, argue against each one
   honestly — what could make it fail, who would not care, what it
   quietly assumes. Then one Yellow Hat line: the strongest upside.
6. Recommend a winner with reasons, but the user decides. If they
   reject it, offer the next option without defending the rejected one.

## Step 5 — Validate before building

For the top 1–3 ideas (see `references/validation.md`):

1. List **assumptions** in three groups: desirability (people want
   it), viability (it can sustain itself), feasibility (it can be
   built/delivered). Mark facts vs assumptions vs opinions.
2. Pick the **riskiest assumption** — the one that kills the idea
   if false.
3. Design the **cheapest behavioral test** for it: fake-door page,
   concierge/manual delivery, pre-sale or deposit, prototype task
   test, landing page with a real sign-up. Behavior beats opinions;
   avoid "would you use this?" surveys as the main test.
4. Set the **kill threshold before running**: metric, number,
   deadline, and what happens on pass / fail / unclear
   (continue / pivot / park). Write it down first.
5. **Prior-art check:** does this already exist? If you can browse,
   search and cite sources; report "unique vs table stakes" —
   what is genuinely different and what is standard. If you cannot
   browse, say the check is unverified and list exactly what to search.
6. If talking to users is the test, use the interview guide in
   `references/validation.md` (past behavior, not future promises).

## Step 6 — Implementation handoff

For each winning idea, produce a **one-page brief**
(`assets/idea-brief.md`):

- Name, one-line description, target person and their job/pain
- The solution and why now; what makes it different
- Smallest useful version (MVP / pretotype scope) and what is
  deliberately left for later
- Riskiest assumption, cheapest test, kill threshold
- **First 3 steps**, each with a "done when…" check
- Risks and open questions

Save the whole session as an **`ideas.md` artifact** when file
access exists: brief, longlist, shortlist with scores, parking lot,
assumptions, experiments, decision log (`assets/decision-log.md`).
In plain chat, present the same content in the reply.

**Never start implementing unasked.** Offer next steps; the user
chooses. If they say go, help build in small verified pieces.

## Guardrails

- **No invented evidence.** No fake market sizes, statistics,
  personas, quotes, competitor claims or scores. Label every claim:
  fact (with source), assumption, or opinion.
- **Honest uncertainty.** "Unverified — check X" beats a confident
  guess. Preprints and single studies are hints, not proof.
- **User's language, plain words.** Explain jargon in one line the
  first time you use it (MVP, pretotype, prior art…). Beginner mode
  is the default; deepen only when asked.
- **Respect constraints.** Budget, skills, time, values, platform
  rules, copyright, eligibility (e.g. country restrictions). Surface
  a blocking constraint early, with a workaround if one exists.
- **No fabricated experience.** Never write ideas, posts or stories
  as if the user lived them. Their real experience comes from them.
- **Safety and legality.** Refuse ideation for harm, deception or
  illegal activity; offer a legitimate alternative direction.
- **One decision at a time.** When the user must choose, present
  options with a recommendation, not an open void.

## Output contracts

- **Spark:** brief line → 10 tagged ideas → top 3 with one-line why
  → one next step.
- **Session:** brief → longlist by round → clusters → scored
  shortlist table → Black Hat notes → validation test for the winner
  → one-page brief.
- **Deep:** Session output + prior-art report with citations,
  assumption map, experiment plan, `ideas.md` artifact.

Keep tables small enough to read on a phone. Long lists go in the
artifact; the chat shows the shortlist and the decision.

## Why this process (evidence in one breath)

AI help raises individual idea quality but makes everyone's ideas
more similar, and seeing AI ideas first can shrink a person's own
thinking — hence user-first capture, banned-list rounds and ordinary
personas. Many ideas predict novelty but not usefulness — hence
separate scoring. Ideas die from untested assumptions — hence
riskiest-assumption tests with pre-set kill thresholds. Sources and
full rationale: see the repository README.
