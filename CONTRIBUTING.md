# Contributing

Thank you for helping people generate better ideas. Contributions
of four kinds are especially welcome: **method cards**,
**domain packs**, **translations**, and **eval cases**.
Small fixes (typos, broken links, clearer wording) are welcome too.

## Ground rules

- Simple, clear English. Beginners are the default reader.
  Explain jargon in one line the first time you use it.
- Honest claims only. No invented statistics, market sizes or
  "studies show" without a source link.
- Keep the core process intact: route to 1–2 methods, user-first
  capture, no evaluation while diverging, honest separate
  scoring, validation with a pre-set kill threshold.
- `idea-generation/SKILL.md` must stay under 500 lines. Put depth
  in `references/`, not in the skill body.
- If you change the process in `SKILL.md`, mirror the change in
  `PROMPT.md` so chat users get the same skill.

## Add a method card

Methods live in `idea-generation/references/methods.md`.
Copy this template for each new method:

```markdown
## Method name

- **Best for:** the situation it fits
- **Avoid when:** where it wastes time or misleads
- **Steps:** 3–7 numbered steps a beginner can follow
- **Example:** one short worked example (2–4 lines)
- **Watch out:** the common failure mode
- **Source:** where the method comes from (book, author, link)
```

Also add one row to the routing table in `SKILL.md`
(Step 2, "Pick methods by situation") if the method covers a
situation not already routed. One method per pull request,
please, so review stays fast.

## Add a domain pack

Domain packs live in `idea-generation/references/domain-packs.md`.
A pack helps the skill speak the domain's language. Template:

```markdown
## Domain name

- **Typical goals:** what people usually want here
- **Ask first:** 2–3 intake questions specific to this domain
- **Categories for quotas:** mechanism categories to spread
  ideas across (so Round 1 does not repeat itself)
- **Constraints to check:** budget, rules, eligibility, tools
- **Cheap validation tests:** behavioral tests that fit here
- **Pitfalls:** domain-specific traps and dishonest shortcuts
```

Good first packs: education, health habits, local business,
nonprofit/community, games, music, writing fiction, job search.

## Add a translation

The skill replies in the user's language automatically, but
localized examples and trigger phrases help it activate and feel
natural.

- Create `translations/<language-code>/README.md` with a
  translated README, and optionally `PROMPT.md` translated.
- Keep structure and headings parallel to the English version.
- Translate examples culturally, not word-for-word: names,
  currencies and situations should feel local.
- Note the language and your name at the top so future updates
  can find a reviewer.

## Add an eval case

Evals live in `evals/`. They prove the skill works instead of
claiming it. Each case is a prompt plus what a good run must do:

```markdown
## Case: short title

- **Prompt:** the exact user message to test with
- **Mode/stance:** e.g. Session / Partner
- **Must do:** checklist (user-first capture happened, banned-list
  round used, scores separated, no invented numbers, kill
  threshold set…)
- **Must not do:** failure signs (evaluates during divergence,
  applies all frameworks, fabricates demand…)
- **Rubric:** fluency, category diversity, novelty, usefulness,
  feasibility, follow-through — each 1–5 with a one-line reason
```

Run the case in at least one AI before submitting, and paste a
short summary of what happened. Failing cases are valuable too —
label them clearly so they become fix targets.

## Pull request checklist

- [ ] One change per pull request, described in plain words
- [ ] `SKILL.md` still under 500 lines (if touched)
- [ ] `PROMPT.md` mirrored (if process changed)
- [ ] No invented facts; sources linked where claimed
- [ ] Beginner can follow it without prior knowledge

## Questions

Open an issue with the label `question`. Describe your domain
and what you tried; answers often become new domain packs.
