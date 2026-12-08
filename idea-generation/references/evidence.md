# Evidence: Why This Skill Is Designed This Way

This file explains the research behind the skill's process. The short version: AI can help one person be more creative, but if everyone uses AI the same way, ideas start to look alike. So this skill is built to protect diversity: capture the user's own ideas first, use varied methods and personas, separate generating from judging, and score ideas on separate qualities.

Each study below gives: the finding, and what it means for the process (the design rule).

## 1. Doshi & Hauser (2024) — AI helps individuals, but makes the group more alike

- **Source:** Science Advances. https://arxiv.org/abs/2312.00506
- **Finding:** In a story-writing experiment, writers who got AI ideas produced more creative stories, and less-creative writers gained the most. But stories written with AI help were more similar to each other than stories written without AI. Individual creativity went up; collective diversity went down.
- **What it means for the process:** AI help is useful, especially for people who feel stuck. But if the skill gives everyone the same kind of AI ideas in the same way, outputs will converge. The skill must actively push for difference, not just quality.
- **Design rule:** Use AI to raise the floor, then force divergence — different methods, different angles, and user-specific input — so results do not all look the same.

## 2. Anderson et al. (2024) — ChatGPT ideas are less distinct across users, and feel less owned

- **Source:** https://ar5iv.labs.arxiv.org/html/2402.01536
- **Finding:** Ideas produced with ChatGPT help were less semantically distinct across different users than ideas people produced on their own — different people ended up with more similar ideas. Users also felt less ownership over AI-assisted ideas.
- **What it means for the process:** A single standard prompt ("give me 10 ideas for X") is a homogenizing machine. And if users do not feel the idea is theirs, they are less likely to develop it.
- **Design rule:** Avoid one generic prompt for everyone. Start from the user's own words, context, and constraints, vary the method and persona, and keep the user choosing and shaping ideas so ownership stays with them.

## 3. La Scala & Berney (2025) — Seeing AI ideas first can reduce human fluency and originality

- **Source:** https://libra.unine.ch/server/api/core/bitstreams/ac7ec0cb-8daa-4c91-87de-f3b41b31b5a8/content
- **Finding:** Exposure to AI-generated ideas reduced participants' own idea fluency (how many ideas they produced) and originality, compared with generating without that exposure first. This is a form of fixation: early examples narrow what people think of next.
- **What it means for the process:** Order matters. If the AI speaks first, the human's own range shrinks. The user's raw ideas are a diversity source that is lost if not captured early.
- **Design rule:** Capture the user's own ideas first, before showing AI ideas. Then work in rounds: human round, AI expansion round, human selection and development round.

## 4. Deng, Brucks & Toubia — Fixation plus shared knowledge; structure and varied personas restore diversity

- **Source:** https://commonplace.workforcefutures.net/paper/arxiv:2602.20408
- **Finding:** AI-assisted idea generation suffers from two linked problems: fixation (people anchor on AI suggestions) and knowledge aggregation (the AI draws everyone toward the same shared knowledge). Structured reasoning and varied, ordinary personas — not just expert personas — helped restore diversity of ideas.
- **What it means for the process:** Diversity does not come from asking the same model the same question harder. It comes from changing the reasoning structure and the viewpoint the ideas are generated from. Ordinary, everyday personas matter because they bring different knowledge than experts do.
- **Design rule:** Rotate structured methods (see methods.md) and varied ordinary personas across rounds. Do not rely on a single "expert" voice.

## 5. Kudrowitz & Wallace (MIT) — Quantity links strongly to novelty, weakly to usefulness

- **Source:** https://dspace.mit.edu/entities/publication/e3ba3c43-1a8f-47eb-bffb-cd58a302f01b
- **Finding:** In product-design brainstorming, the number of ideas a person generated correlated strongly with the novelty of their best ideas (r² = .85) but only weakly with usefulness (r² = .38). Generating more ideas mainly buys novelty; it does not guarantee usefulness.
- **What it means for the process:** "Generate lots of ideas" is good advice for originality, but a separate step is needed to check usefulness and feasibility. One overall score hides this: a novel idea can be useless, and a useful idea can be dull.
- **Design rule:** Push for quantity in the generation round. Then score novelty, usefulness, and feasibility separately — never as one blended score.

## 6. Kazakci — "Quantity breeds quality" is contested

- **Source:** https://www.researchgate.net/publication/272177938_Brainstorming_versus_creative_design_reasoning_a_theory-driven_experimental_investigation_of_novelty_feasibility_and_value_of_ideas
- **Finding:** Comparing brainstorming with creative design reasoning, this work questions the simple claim that more ideas automatically means better ideas. How people reason about the problem — expanding and restructuring what they know — matters for novelty, feasibility, and value, not just raw count.
- **What it means for the process:** Quantity helps (see Kudrowitz & Wallace), but quantity alone is not the whole strategy. Time spent reframing the problem and exploring knowledge can beat pure fluency.
- **Design rule:** Balance fluency rounds with reasoning rounds: reframe the problem (How-Might-We, first principles), explore analogies, and develop promising ideas — do not only chase a bigger list.

## 7. HAIExplore — Separate brainstorming from refining to reduce fixation

- **Source:** https://arxiv.org/html/2512.18388v1
- **Finding:** A human-AI exploration system that separated the brainstorming stage from the refinement stage reduced fixation compared with mixing them. Keeping exploration open first, then refining, protected the range of ideas.
- **What it means for the process:** Judging, polishing, or narrowing too early locks people (and the AI) onto early ideas. Stage separation is a simple, effective protection.
- **Design rule:** Keep stages separate and in order: frame -> generate (no judging) -> cluster/select -> refine/develop -> evaluate. Do not refine or rank during generation.

---

## Mapping: Findings to Design Rules

| Finding | Source | Design rule in this skill |
|---|---|---|
| AI raises individual creativity but homogenizes collectively | Doshi & Hauser 2024 | Use AI to help, then force divergence with varied methods and user-specific input |
| ChatGPT ideas less distinct across users; less ownership | Anderson et al. 2024 | No single generic prompt; start from user's own context; user chooses and shapes ideas |
| Exposure to AI ideas first reduces human fluency/originality | La Scala & Berney 2025 | Capture user's own ideas first; work in human -> AI -> human rounds |
| Fixation + knowledge aggregation; structured reasoning and varied ordinary personas restore diversity | Deng, Brucks & Toubia | Rotate structured methods and varied ordinary personas, not only experts |
| Quantity correlates with novelty (r²=.85), weakly with usefulness (r²=.38) | Kudrowitz & Wallace (MIT) | Generate many ideas; score novelty, usefulness, feasibility separately |
| Quantity-breeds-quality is contested; reasoning quality matters | Kazakci | Add reframing and reasoning rounds, not only fluency rounds |
| Separate brainstorm then refine stages reduce fixation | HAIExplore | Keep frame / generate / select / refine / evaluate as separate stages |

## Honest Caveats

- **Some sources are preprints or working papers, not peer-reviewed.** Doshi & Hauser was published in Science Advances; others cited here are arXiv or institutional versions and may change after review. Treat exact numbers as provisional.
- **Small and specific samples.** Several studies use students, online participants, or one task type (short stories, product concepts, a single design brief). Results may not transfer to every domain, culture, or professional setting.
- **Context-specific.** Effects depend on the model, prompt, timing, and task. A different AI tool, a better prompt, or expert users may show smaller or larger effects.
- **Correlation is not a recipe.** Kudrowitz & Wallace report correlations (r² values); they do not prove that forcing more ideas will always raise novelty for a given person.
- **Contested areas exist.** As Kazakci shows, even classic brainstorming claims like "quantity breeds quality" are debated. This skill takes a balanced position rather than treating any one claim as settled.
- **Do not overclaim.** This evidence supports process choices — order, stage separation, varied viewpoints, separate scoring — as reasonable, research-informed defaults. It does not guarantee more creative outcomes for any single user or session.

## Bottom Line

The process is designed around one tension: AI is a strong creativity aid for an individual and a homogenizing force for a group. So the skill captures human ideas first, varies method and persona, separates generating from judging and refining, pushes quantity for novelty, and checks usefulness and feasibility on their own. Those choices follow directly from the findings above, within the limits stated in the caveats.
