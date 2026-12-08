# Idea Generation Methods

Simple, practical methods for AI assistants and beginners. Pick one method for the situation, follow its steps, then judge ideas later. Do not mix too many methods in one round.

## Routing Table: Situation -> Method

| Situation | Start with | Why |
|---|---|---|
| Improve an existing product, service, or process | SCAMPER | Gives 7 clear ways to change what already exists |
| Two goals conflict (e.g. stronger but lighter, cheaper but better) | TRIZ-lite | Built for trade-offs; looks for a win-win, not a compromise |
| Stuck in obvious answers; need a fresh angle | Lateral thinking | Forces a jump away from the usual path |
| Many parts or options can be combined | Morphological analysis | Maps all parts, then mixes combinations on purpose |
| Assumptions may be wrong; copying others is not working | First principles | Rebuilds from basic facts |
| You do not know what users really want | Jobs To Be Done | Focuses on the progress the user is trying to make |
| Market is crowded; competitors all look the same | Blue Ocean (ERRC grid) | Removes and adds factors to create new space |
| A group argues, or one viewpoint dominates | Six Thinking Hats | Everyone looks from the same angle at the same time |
| Normal brainstorming gives weak or repeated ideas | Reverse brainstorming | Asking how to make it worse reveals hidden causes |
| Problem is hard, but nature or another field solved something similar | Analogy / biomimicry | Borrows a working pattern from elsewhere |
| Budget, time, tools, or rules feel like a block | Constraint flips | Turns a limit into a design tool |
| Problem is vague, too big, or too narrow | How-Might-We framing | Turns a problem into a clear, open question |
| Need a full process from problem to tested solution | Design Thinking / Double Diamond | Separates exploring the problem from exploring solutions |

**Quick rule:** If you are not sure, start with How-Might-We to frame the problem, generate with SCAMPER or lateral thinking, then judge with Six Thinking Hats.

---

## 1. SCAMPER

**When to use:** You have something that already exists and want new versions of it.

**Steps:**
1. Name the product, service, or process in one line.
2. Go through each letter and force at least 2 ideas per letter:
   - **S — Substitute:** Replace a part, material, person, place, or step.
   - **C — Combine:** Merge with another product, feature, or audience.
   - **A — Adapt:** Borrow an idea from another field or past solution.
   - **M — Modify / Magnify / Minimize:** Make it bigger, smaller, stronger, simpler, or change shape or tone.
   - **P — Put to another use:** Use it for a different job, user, or place.
   - **E — Eliminate:** Remove a part, step, cost, or rule.
   - **R — Reverse / Rearrange:** Flip the order, role, or direction.
3. Keep all ideas, even strange ones. Do not judge yet.
4. Pick the 3 most promising and describe each in 2-3 lines.

**Example prompt:**
```text
Use SCAMPER on [product/service]. For each letter (Substitute, Combine, Adapt,
Modify, Put to another use, Eliminate, Reverse), give 2 concrete ideas.
Do not judge quality yet. End with the 3 most promising ideas and why.
```

**Limits:** Needs a starting point, so it is weak for brand-new problems. Can produce small tweaks instead of truly new ideas if you stay too safe.

## 2. TRIZ-lite

**When to use:** Improving one thing makes another thing worse. Example: faster but less safe, cheaper but lower quality.

**Steps:**
1. State the contradiction: "We want [A], but that hurts [B]."
2. Ask: "How can we get A without losing B?" Do not accept a middle compromise yet.
3. Scan the 12 principles below. Pick 3 that might apply.
4. For each principle, write one concrete idea for your problem.
5. Check: does the idea remove the trade-off, or only move it?

**Top 12 inventive principles (from 40 in full TRIZ):**
1. **Segmentation** — Split an object or process into independent parts.
2. **Taking out / Extraction** — Remove the harmful or useless part; keep only what is needed.
3. **Local quality** — Make each part work best for its own local job, not one setting for all.
4. **Asymmetry** — Change a symmetric shape or process to fit real conditions.
5. **Merging / Combining** — Join similar objects or steps so they work together.
6. **Universality** — Make one thing do several jobs, so other things are not needed.
7. **Nested doll** — Put one thing inside another, or make it pass through another.
8. **Preliminary action** — Do a needed change in advance, before it is urgent.
9. **Beforehand cushioning** — Prepare for failure in advance to reduce harm.
10. **Equipotentiality** — Change conditions so no energy is wasted fighting gravity or position.
11. **The other way round** — Do the opposite action, or make moving parts fixed and fixed parts moving.
12. **Dynamics** — Make parts adjustable, flexible, or able to change by themselves.

**Example prompt:**
```text
Our contradiction: we want [A] but it hurts [B]. Use TRIZ-lite.
Pick 3 principles from: segmentation, extraction, local quality, asymmetry,
merging, universality, nested doll, preliminary action, beforehand cushioning,
equipotentiality, the other way round, dynamics. For each, give one concrete
idea that gets A without losing B. No compromise ideas.
```

**Limits:** Full TRIZ is complex and technical. This lite version is a prompt for ideas, not an engineering proof. Some principles will not fit non-technical problems.

## 3. Lateral Thinking

**When to use:** Answers are obvious, repeated, or blocked by habit. You need a jump, not more logic.

**Steps — use one tool per round:**
1. **Random entry:** Pick a random word or image (e.g. "river", "hotel", "seed"). List its features. Force a link from each feature to your problem.
2. **Provocation / Po:** Make a deliberate impossible statement starting with "Po": "Po, cars have no wheels." Then ask: what useful idea hides inside it? What would have to change?
3. **Reversal:** Flip a normal assumption: users serve the product, the store comes to the customer, payment happens before value. Explore the flipped world seriously for 5 minutes.
4. Write down every idea the jump creates, without judging.
5. After the round, translate the best strange ideas into practical versions.

**Example prompt:**
```text
Problem: [problem]. Use lateral thinking in 3 short rounds:
1) Random entry with the word "[random word]" — force 5 links to the problem.
2) Provocation: "Po, [impossible statement]" — extract 3 useful ideas from it.
3) Reversal: flip our main assumption and give 3 ideas.
Do not judge until the end, then name the 2 best practical versions.
```

**Limits:** Produces wild ideas that need translation work. Feels silly to some groups. Weak if you judge during the round — judgment kills the jump.

## 4. Morphological Analysis

**When to use:** A solution has several parts, and each part has several options. Good for products, services, content formats, and business models.

**Steps:**
1. List the key dimensions (parts). Example for a course: audience, format, length, price model, support.
2. Under each dimension, list 3-5 options. Include one unusual option per dimension.
3. Build a grid: dimensions as columns, options as rows.
4. Pick one option from each column to make a combination. Make at least 5 combinations: 1 safe, 2 mixed, 2 strange.
5. Name each combination and describe it in one line.
6. Remove combinations that are impossible, then compare the rest.

**Example prompt:**
```text
Use morphological analysis for [problem]. List 5 dimensions, with 4 options
each (include one unusual option per dimension). Then create 5 combinations:
1 safe, 2 mixed, 2 strange. Name each combination and describe it in one line.
```

**Limits:** Combinations grow fast (5 dimensions x 4 options = 1,024 mixes). Keep dimensions few. It combines known options; it does not invent new options by itself.

## 5. First Principles

**When to use:** Everyone copies each other, costs or rules seem fixed, or you suspect the basic assumptions are wrong.

**Steps:**
1. State the problem and the usual solution.
2. List every assumption behind the usual solution ("it must be...", "it always costs...").
3. For each assumption, ask: "Is this a law of physics, a law, a real limit — or just habit?"
4. Keep only the facts you cannot break: real needs, physical limits, true costs of materials/time.
5. Rebuild a solution from those facts only, as if no one had solved it before.
6. Compare the rebuilt solution with the usual one. Note what is cheaper, simpler, or different.

**Example prompt:**
```text
Use first principles on [problem]. List the assumptions behind the usual
solution. Mark each as: physical fact, legal rule, real cost, or just habit.
Keep only unbreakable facts, then rebuild a solution from those facts alone.
Compare it with the usual solution.
```

**Limits:** Slow and hard. Easy to call something a "fact" when it is still an assumption. Not needed for small, routine problems.

## 6. Jobs To Be Done (JTBD)

**When to use:** You need to understand why people buy, use, or switch to something — before inventing features.

**Steps:**
1. Pick a specific user in a specific situation. Not "everyone".
2. Complete: "When [situation], I want to [progress], so I can [outcome]."
3. Separate the job into: functional (task done), emotional (feel better), social (look good to others).
4. Ask what they use now, what frustrates them, and what would make them switch.
5. List ideas that do the job better, faster, cheaper, or with less stress — not just more features.
6. Check each idea against the job statement. If it does not help the progress, drop it.

**Example prompt:**
```text
Use Jobs To Be Done for [user] in [situation]. Write the job as:
"When..., I want to..., so I can..." Cover functional, emotional, and social
parts. Then give 8 ideas that help this progress, and say what current
solution each idea would replace.
```

**Limits:** Needs real user knowledge; guessing the job gives false confidence. It explains demand well but does not by itself design the solution.

## 7. Blue Ocean — ERRC Grid

**When to use:** A crowded market where competitors compete on the same factors (price, features, speed) and margins keep shrinking.

**Steps:**
1. List the factors your industry competes on (price, range, service, quality, etc.).
2. Fill the ERRC grid:
   - **Eliminate:** Which factors can we remove completely? (Industry takes them for granted.)
   - **Reduce:** Which factors can we cut well below the industry standard?
   - **Raise:** Which factors should we push well above the standard?
   - **Create:** Which new factors, never offered before, can we add?
3. The point: lower cost (Eliminate + Reduce) and raise value (Raise + Create) at the same time.
4. Write the new offer in one sentence for a new or ignored customer group.
5. Test: is it clearly different, and can we deliver it at a workable cost?

**Example prompt:**
```text
Use the Blue Ocean ERRC grid for [business/market]. First list the factors
competitors compete on. Then fill Eliminate, Reduce, Raise, Create with
specific items. End with a one-sentence new offer and who it is for.
```

**Limits:** "Create" ideas can be costly or unproven. Removing factors can anger current customers. A grid is a strategy sketch, not proof the market wants it.

## 8. Six Thinking Hats

**When to use:** A group (or one person) needs to look at an idea from all sides without arguing. Also good for judging ideas after generating them.

**Steps:**
1. Take one idea or decision at a time.
2. Go hat by hat. Everyone wears the same hat at the same time:
   - **White hat — Facts:** What do we know? What data is missing?
   - **Red hat — Feelings:** Gut reactions, likes, fears. No need to justify.
   - **Black hat — Caution:** Risks, problems, why it might fail.
   - **Yellow hat — Benefits:** Value, best case, why it could work.
   - **Green hat — Creativity:** New options, fixes, alternatives.
   - **Blue hat — Process:** Summary, decision, next steps. (Use blue to open and close.)
3. Keep each hat short (3-5 minutes or 3-5 points).
4. End with the blue hat: decision or next test.

**Example prompt:**
```text
Use Six Thinking Hats on this idea: [idea]. Give 3-5 points per hat:
White (facts), Red (feelings), Black (risks), Yellow (benefits),
Green (new options/fixes), Blue (summary and next step).
Keep hats separate; do not mix criticism into other hats.
```

**Limits:** Can feel formal or slow for small decisions. It judges and improves ideas more than it creates brand-new ones (green hat aside).

## 9. Reverse Brainstorming

**When to use:** Direct brainstorming is stuck, or you need to find hidden causes of a problem.

**Steps:**
1. Flip the question: "How could we cause this problem?" or "How could we make it much worse?"
2. Brainstorm freely. Be specific and a little playful. Aim for quantity.
3. List the worst ideas. Group them into themes.
4. Reverse each theme into a positive action: "Ignore customers" becomes "Answer within 1 hour."
5. Check the reversed list for ideas you had not thought of before.
6. Pick 3 actions to test.

**Example prompt:**
```text
Reverse brainstorming: How could we make [problem] much worse?
Give 15 specific ways. Group them into themes, then reverse each theme
into a positive action. End with the 3 strongest actions to test.
```

**Limits:** The flip must be reversed carefully, or you only get obvious opposites. Keep it playful; do not use it to blame people.

## 10. Analogy / Biomimicry

**When to use:** The problem is hard in your field, but a similar problem is solved in nature or another industry.

**Steps:**
1. Restate your problem as a function: "We need to [verb] + [thing] under [condition]." Example: "move water uphill with little energy."
2. Ask: "Who or what already does this well?" Nature (animals, plants), other industries, history, sports, games.
3. Study how that source works — the mechanism, not just the look.
4. Map the mechanism onto your problem: what is the equivalent part, flow, or rule?
5. Generate 3-5 ideas from the mapping.
6. Check where the analogy breaks. Fix or drop ideas that depend on the broken part.

**Example prompt:**
```text
Use analogy/biomimicry for [problem]. Restate it as a function:
"We need to [verb] [thing] under [condition]." Find 3 sources in nature or
other industries that do this well. Explain each mechanism in one line,
then map it to our problem as a concrete idea. Note where each analogy breaks.
```

**Limits:** A pretty analogy can hide real differences (scale, materials, cost). Always check the mechanism, not the surface.

## 11. Constraint Flips

**When to use:** Limits on money, time, people, tools, or rules feel like they block every idea.

**Steps:**
1. List your constraints: budget, deadline, team size, tools, rules, audience.
2. Pick one constraint and flip it:
   - **Remove it:** "What if money/time were unlimited?" (Reveals what you really want.)
   - **Tighten it hard:** "What if we had 10% of the budget / 1 day / 1 person?" (Forces simplicity.)
   - **Make it the feature:** "What if the limit is the selling point?" Example: a tiny menu, a 1-page report, no-app-needed.
3. Generate 5 ideas per flip.
4. Bring ideas back to reality: keep the core trick, adjust the rest.
5. Pick ideas that work within real constraints, or that show a constraint was fake.

**Example prompt:**
```text
Our constraints: [list]. Use constraint flips on [main constraint]:
1) Remove it completely — 5 ideas. 2) Tighten it to 10% — 5 ideas.
3) Make it the feature — 5 ideas. Then say which ideas can work
under our real constraints, and how.
```

**Limits:** Unlimited versions can be fantasy with no path back. Tight versions can cut quality. The value is in step 4 — translating back.

## 12. How-Might-We (HMW) Framing

**When to use:** At the start. The problem is vague ("improve sales"), too big, or already contains a hidden solution ("build an app to...").

**Steps:**
1. Write the problem in plain words. Who has it? When? What hurts?
2. Turn it into questions starting with "How might we...?"
3. Make 3 versions: narrow, medium, broad. Example: "...help new users finish signup?" / "...make first use easy?" / "...make learning feel effortless?"
4. Check each HMW: Does it name a user? Is it open (many possible answers)? Does it avoid naming the solution? Is it small enough to act on?
5. Pick the medium one for idea generation. Keep the others for later rounds.
6. Generate ideas against that one question only.

**Example prompt:**
```text
Turn this problem into How-Might-We questions: [problem].
Give narrow, medium, and broad versions. Each must name the user,
stay open to many answers, and not name a solution.
Recommend one to start with and say why.
```

**Limits:** A good question does not guarantee good ideas. Too broad wastes time; too narrow hides better solutions. Reframe if ideas keep repeating.

## 13. Design Thinking / Double Diamond

**When to use:** You need a full process, not just ideas — from understanding people to a tested solution. Good for products, services, and social problems.

**Steps:**
1. **Discover (diverge):** Talk to users, observe, gather facts. Do not solve yet.
2. **Define (converge):** Pick the real problem. Write it as one clear statement or HMW question.
3. **Develop (diverge):** Generate many ideas (use SCAMPER, lateral thinking, etc.). Build rough prototypes of the best few.
4. **Deliver (converge):** Test prototypes with real users. Keep, fix, or drop based on evidence.
5. Loop back when tests show the problem or solution was wrong. The two diamonds are: explore/define the problem, then explore/refine the solution.

**Example prompt:**
```text
Use the Double Diamond for [challenge]. Stage 1 Discover: what should we
learn and from whom? Stage 2 Define: write one problem statement.
Stage 3 Develop: give 8 idea directions. Stage 4 Deliver: how would we
prototype and test the top 2 cheaply? Keep stages separate.
```

**Limits:** Takes more time than a single brainstorm. Needs real user contact; without it, "empathy" is guessing. Overkill for small, well-understood tasks.

---

## Choosing and Combining

- **Frame first:** How-Might-We or Jobs To Be Done, so you solve the right problem.
- **Generate second:** One generating method per round (SCAMPER, lateral, morphological, reverse, analogy, constraint flips, TRIZ-lite).
- **Judge last:** Six Thinking Hats, or score novelty, usefulness, and feasibility separately.
- **Keep rounds separate:** Generate without judging; judge without generating. Mixing them early reduces both quantity and originality.
