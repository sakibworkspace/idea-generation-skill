# Scoring Ideas Honestly

Use this guide to compare ideas without fooling yourself.

The goal is not to find a magic number. The goal is to make
trade-offs visible, show what you do not know, and choose a
next test.

For AI assistants: follow the honest-scoring rules in section 5.
Never invent numbers to fill a table.

## 1. Score Novelty, Usefulness, and Feasibility Separately

Always score these three separately:

- **Novelty** — How new or different is it?
- **Usefulness** — How much does it help a real person?
- **Feasibility** — How easily can we actually do it?

Never combine them into one blended "creativity score."
A blended score hides trade-offs.

Example: An idea can be very new (Novelty 5) but useless
(Usefulness 1). Another can be useful (5) but hard to build
(Feasibility 1). One total number would hide both problems.

Show all three scores side by side. Then explain the trade-off
in words.

### 1.1 Novelty rubric (1-5)

| Score | Meaning |
|---|---|
| 1 | Copy of something common. Many people already do this in the same way. |
| 2 | Small twist on a common idea. Slightly different angle, format, or audience. |
| 3 | Clear new combination. Known parts, but put together in a way few people use. |
| 4 | Strongly different. Most alternatives do not offer this. People would notice the difference. |
| 5 | Truly new approach. No close example found after a real search. This claim needs evidence. |

Rule: If you have not searched for prior art, do not give 4 or 5.
Write `unknown — get via prior-art search` instead. See
`validation.md`, section 5.

### 1.2 Usefulness rubric (1-5)

| Score | Meaning |
|---|---|
| 1 | Nice to have. No clear problem, or the problem is rare and small. |
| 2 | Helps a little. Saves a few minutes or removes a minor annoyance. |
| 3 | Helps clearly. Solves a real problem for a specific group of people. |
| 4 | Helps a lot. Saves significant time, money, or effort, or removes a painful problem. |
| 5 | Essential. People actively search for this, pay for alternatives, or struggle without it. |

Ask: Who has this problem? How often? What do they do now?
If you cannot answer, lower the score or mark it unknown.

### 1.3 Feasibility rubric (1-5)

| Score | Meaning |
|---|---|
| 1 | Very hard. Needs skills, money, permission, or technology we do not have. |
| 2 | Hard. Possible, but needs major learning, cost, or help from others. |
| 3 | Medium. Doable with current skills and budget, but needs real effort and time. |
| 4 | Easy. We have the skills and tools. A first version is possible in days. |
| 5 | Very easy. We can make a first version today with what we already have. |

Feasibility is about *us*, not about people in general.
The same idea can be Feasibility 5 for one person and 1 for
another. State whose skills and resources you assumed.

## 2. ICE: Fast Prioritization

Use ICE when you have many ideas and need a quick ranking
for what to try first.

```text
ICE = Impact x Confidence x Ease
```

Score each part from 1 to 10.

| Part | Question | 1 means | 10 means |
|---|---|---|---|
| Impact | If it works, how much good does it do? | Almost no effect | Very large effect on the main goal |
| Confidence | How sure are we that it will work? | Pure guess, no evidence | Strong evidence from past tests or data |
| Ease | How easy is it to do a first version? | Very hard, slow, or expensive | Can do today, cheap and simple |

ICE range: 1 to 1,000. Higher is better to try first.

Notes:

- ICE is for sorting, not for truth. A high ICE score does
  not prove an idea is good.
- Confidence is the honesty check. If you have no evidence,
  Confidence must be low, even if Impact looks high.
- Always show Impact, Confidence, and Ease separately.
  Do not show only the total.
- If two ideas have similar ICE totals, prefer the one with
  higher Confidence, or the one you can test faster.

## 3. RICE: When Reach Data Exists

Use RICE when you have real data about how many people an
idea will reach. Do not use RICE when reach is a guess.

```text
RICE = (Reach x Impact x Confidence) / Effort
```

| Part | Meaning | Scale |
|---|---|---|
| Reach | How many people will this affect in a set period? | Real number per period, e.g. people per month. Must come from data. |
| Impact | How much does it help each person? | 3 = huge, 2 = high, 1 = medium, 0.5 = low, 0.25 = minimal |
| Confidence | How sure are we? | 100% = high, 80% = medium, 50% = low |
| Effort | How much work to build and deliver? | Person-weeks or person-months. Pick one unit and keep it for all ideas. |

Example calculation, with made-up teaching numbers only:

```text
Reach 1,000 people/month x Impact 1 x Confidence 80%
  / Effort 2 person-weeks = 400
```

Rules:

- State the time period for Reach, for example "per month."
- State where Reach came from: analytics, sales records,
  a survey, or another named source.
- If Reach is unknown, do not use RICE. Use ICE instead,
  and write how you will get reach data.
- Never invent reach, market size, or revenue to make RICE
  look complete. See section 5.

## 4. Impact x Risk Matrix for Assumptions

Every idea rests on assumptions. Some assumptions matter
more than others.

For each key assumption, ask two questions:

- **Impact:** If this assumption is wrong, how badly does
  the idea fail?
- **Risk:** How likely is it that this assumption is wrong,
  or how little evidence do we have?

|  | Low risk | High risk |
|---|---|---|
| **High impact** | Protect it. Keep checking, but do not test first. | **Test first.** This can kill the idea. |
| **Low impact** | Ignore for now. | Note it. Test later only if it is cheap. |

Rule: **Test high-impact + high-risk assumptions first.**
Do not spend weeks building parts that depend on an untested
assumption that could kill the whole idea.

Example assumptions:

- "People will pay for this." — High impact, high risk if
  no one has paid yet. Test first.
- "We can learn the editing software." — Low impact, low
  risk if similar tools are already known. Test later.

See `validation.md` for how to list and test assumptions.

## 5. Honest-Scoring Rules

These rules apply to every score, table, and recommendation.

### 5.1 Leave blanks when data is missing

If you do not know a number, leave it blank or write:

```text
unknown — get via [specific method]
```

Examples:

- `unknown — get via YouTube Analytics, last 28 days`
- `unknown — get via 5 customer interviews`
- `unknown — get via a landing page test with 100 visitors`

A blank with a plan is more useful than a fake number.

### 5.2 Never invent numbers

Never invent:

- Reach, audience size, or market size
- Revenue, price people will pay, or conversion rates
- Competitor numbers, search volume, or growth rates
- Survey results or user quotes

If a number is not from the user, a named source, or a real
test, it does not go in the table as a fact.

Teaching examples are allowed only when clearly labeled
as examples, like the RICE example in section 3.

### 5.3 Use confidence labels, with a reason

Add a confidence label to important scores:

| Label | Meaning |
|---|---|
| High | Based on measured data or repeated real behavior. |
| Medium | Based on some evidence, but with gaps. |
| Low | Based mostly on opinion, hope, or a guess. |

Always add why, in a few words.

Example: `Usefulness 4 (Medium — 3 viewers asked for this,
but no one has paid or signed up yet).`

### 5.4 Distinguish measured, estimated, and guessed

Label every important number as one of these:

- **Measured** — Counted from real data. Name the source
  and date or period.
- **Estimated** — Calculated from real data with a stated
  method. Show the method.
- **Guessed** — No data behind it. Say so plainly.

Do not present a guess in the same way as a measured fact.
Do not hide a guess inside a total.

### 5.5 Show the reasoning in one line

For each score, give one short line of reasoning.

Good: `Feasibility 4 — we already have the camera and
editing skills; first video in 2 days.`

Bad: `Feasibility 4` with no reason.

If you cannot write the reasoning line, you do not yet
understand the score. Lower the confidence or mark it
unknown.

### 5.6 More rules

- Score the idea as described, not a better imaginary version.
- Compare ideas using the same scales, period, and effort unit.
- Do not change scales halfway to make a favorite idea win.
- If new evidence arrives, update the score and note what changed.
- A recommendation must mention trade-offs and unknowns,
  not only the highest total.

## 6. Worked Example: A Small YouTube Channel

Context: A small YouTube channel teaches graphic design to
beginners. The creator can record and edit video, has no
team, and has a small budget. Subscriber count and average
views are not given, so reach is unknown.

Four ideas:

- **A. Weekly design critique:** Viewers send designs; the
  creator reviews 3 each week in one video.
- **B. Paid 4-week live course:** Live classes with homework
  and feedback, sold for a fee.
- **C. Free templates pack:** Downloadable templates in
  exchange for an email signup.
- **D. Short tips series:** One 60-second design tip per day
  for 30 days.

### 6.1 Separate scores, with reasoning

| Idea | Novelty | Usefulness | Feasibility | One-line reasoning |
|---|---|---|---|---|
| A. Weekly critique | 3 | 4 | 4 | Known format, new for this channel; viewers get direct feedback; skills and tools already exist. |
| B. Paid live course | 2 | 5 | 2 | Common offer; strong help if students finish; needs curriculum, payment setup, and live teaching time. |
| C. Free templates pack | 2 | 3 | 4 | Common lead magnet; saves beginners time; templates can be made from past work. |
| D. Short tips series | 1 | 3 | 5 | Very common format; small help each day; one tip can be recorded and edited today. |

Confidence notes:

- A Usefulness 4 (Medium — viewers comment asking for
  feedback, but none have submitted work yet).
- B Usefulness 5 (Low — no one has paid or joined a waitlist;
  willingness to pay is untested).
- C Usefulness 3 (Low — download demand is untested).
- D Feasibility 5 (High — creator already makes short videos).

### 6.2 ICE scores

| Idea | Impact (1-10) | Confidence (1-10) | Ease (1-10) | ICE | Reach |
|---|---|---|---|---|---|
| A. Weekly critique | 7 | 6 | 7 | 294 | unknown — get via YouTube Analytics, last 28 days |
| B. Paid live course | 10 | 3 | 3 | 90 | unknown — get via waitlist signups before building |
| C. Free templates pack | 6 | 4 | 7 | 168 | unknown — get via landing page visits and downloads |
| D. Short tips series | 5 | 7 | 9 | 315 | unknown — get via Shorts analytics after 7 days |

RICE is not used here. Reach data does not exist yet, so
RICE numbers would be invented. That is not allowed.

Other unknowns:

- Price students will pay for B:
  `unknown — get via pre-sale or deposit test`
- Email signup rate for C:
  `unknown — get via landing page test`
- Time to make templates for C: estimated 2-3 days
  (Estimated — based on reusing past design files).

### 6.3 Recommendation, with trade-offs

Do not choose only by the highest ICE total.

- **D has the highest ICE (315)** because it is very easy
  and low risk. Trade-off: Novelty is 1 and each tip helps
  only a little. It builds habit and reach, but it may not
  create income or deep loyalty.
- **A is close (294)** with higher Usefulness and Novelty.
  Trade-off: it needs viewers to submit work. That behavior
  is untested, so Confidence is only 6.
- **C (168)** can build an email list, which is valuable
  later. Trade-off: demand is untested, and a free pack
  does not prove people will pay.
- **B has the highest Impact and Usefulness, but the
  lowest ICE (90).** Confidence is low and Ease is low.
  Building the full course now would be the riskiest move.

Recommended order:

1. Start D for 7 days to build rhythm and get real reach data.
2. Test A with one critique video. Ask viewers to submit
   work by a clear deadline. Submissions are real evidence.
3. If A gets submissions, test B with a waitlist or small
   deposit before building the course. Do not build B first.
4. Make C only after checking which templates viewers
   actually ask for.

This plan tests the riskiest assumption — "people will
take action, not just watch" — before spending weeks on
the paid course.

## 7. Quick Checklist Before You Share Scores

- [ ] Novelty, Usefulness, Feasibility shown separately?
- [ ] One-line reasoning for each score?
- [ ] Confidence label and reason where it matters?
- [ ] Measured, estimated, and guessed clearly labeled?
- [ ] Unknowns left blank with "get via ..." plan?
- [ ] No invented reach, market size, or revenue?
- [ ] ICE parts shown, not only the total?
- [ ] RICE used only with real reach data?
- [ ] Recommendation explains trade-offs, not just totals?
- [ ] Next step is a test, not just "build it"?
